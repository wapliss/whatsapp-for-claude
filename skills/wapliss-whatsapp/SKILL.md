---
name: wapliss-whatsapp
description: >
  Use this skill when the user wants to read, search or summarize their
  WhatsApp chats, groups or latest messages, see group members, or send a
  WhatsApp text, image, document, audio, video, location, contact, poll, or
  forwarded message through Wapliss, reply to, react to, edit or delete a
  message, check their Wapliss account status, or
  asks about WhatsApp capabilities.
  Example requests: "Summarize my latest WhatsApp messages", "Read my last
  messages from Laura", "What did they say in the family group?", "Send a
  WhatsApp message to Alex", "Check my Wapliss account", "Connect Wapliss to
  Claude".
metadata:
  version: "0.9.0"
---

# Wapliss WhatsApp

Use the Wapliss MCP connector. Reply in the user's language. Authenticate with
the connector's **Connect** flow; never ask for API keys, WhatsApp credentials,
or local configuration. The connector targets Wapliss's MCP service, not its
GitHub source repository.

## Getting started

1. Connect the Wapliss connector and sign in to your Wapliss account (OAuth).
2. Link your phone once in the Wapliss panel at https://wapliss.com/app/connect
   by scanning the QR code (WhatsApp > Linked devices > Link a device).
3. Ask, for example, "Summarize my latest WhatsApp messages".

If a tool answers `account_awaiting_qr` or `instance_not_connected`, the phone
is not linked yet: send the user to the action URL in the error.

## Tools

Read (only the authenticated user's own account):

| Tool | Use it to | Key arguments |
| --- | --- | --- |
| `get_chats` | List or find chats and groups | `query`, `type` (`all`, `individual`, `group`), `unread_only`, `limit` (1-50), `cursor` |
| `get_chat_history` | Read one chat or group | `chat_id` (from `get_chats`, a +number or the exact name), `limit`, `before` |
| `get_message` | Get one message | `chat_id`, `message_id` |
| `get_last_incoming_messages` | Latest received messages, all chats | `limit`, `since` (ISO 8601), `include_groups` |
| `get_last_outgoing_messages` | Latest sent messages, all chats | `limit`, `since` |
| `get_group` | Group name, description, admins, participants | `chat_id`, `refresh` |
| `get_account_status` | Plan, usage, quota, link status | none |

Send (state-changing: people receive it right away):

| Tool | Arguments |
| --- | --- |
| `send_text_message` | `chat_id`, `text` |
| `send_image` | `chat_id`, `url`, optional `caption` |
| `send_document` | `chat_id`, `url`, `file_name`, optional `caption` |
| `send_audio` | `chat_id`, `url` |
| `send_video` | `chat_id`, `url`, optional `caption` |
| `send_location` | `chat_id`, `latitude`, `longitude`, optional `name`, `address` |
| `send_contact` | `chat_id`, `contact_phone`, `contact_name` |
| `send_poll` | `chat_id`, `question`, `options` (2-12) |
| `forward_messages` | `chat_id`, `message_ids` |
| `reply_message` | `chat_id`, `message_id`, `text` (quotes that message) |

Act on an existing message or chat (`message_id` comes from the read tools):

| Tool | Use it to | Arguments |
| --- | --- | --- |
| `send_reaction` | React with an emoji (empty `emoji` removes it) | `chat_id`, `message_id`, `emoji` |
| `edit_message` | Change a text the user sent in the last 15 minutes | `chat_id`, `message_id`, `text` |
| `delete_message` | Delete the user's own message for everyone; cannot be undone | `chat_id`, `message_id` |
| `mark_read` | Mark as read; the other person may see the read receipt | `chat_id`, `message_id` |
| `set_typing` | Show or hide "typing" | `chat_id`, `typing` (true or false) |

`chat_id` values come from `get_chats` (`pn:...` for people, `grp:...` for
groups) or are phone numbers with country code (`+5492995551234`). Media URLs
must be public HTTPS links or base64 `data:` URLs.

## Voice notes, photos and files

- Voice notes are transcribed when they arrive; read `media.transcript` and say
  it is a transcript.
- Photos carry an automatic description and their visible text
  (`media.description`). `get_message` can also return the full file. Never
  identify people by their face.
- On the Free plan, opening a full photo, document or video uses one of the 10
  weekly files. Use the transcript or description when that is enough.

## Sending safely

- Send only what the user asked for. If the recipient or the content is
  ambiguous, confirm the exact recipient and text first.
- To find a recipient by name, call `get_chats` with `query`. If several chats
  match, ask which one. Never invent numbers or chat IDs.
- Never send bulk or unsolicited messages, and never turn a one-to-one request
  into a broadcast.
- Do not send messages from scheduled or background tasks unless the user set
  up that exact message and recipient.
- Before `delete_message` or `edit_message`, show the exact message and get a
  clear yes. Use `mark_read` and `set_typing` only when the user asks.
- Check `status` in the result. `sent`: it left the user's WhatsApp, which does
  not prove it was delivered or read. `failed`: not sent; give the
  reason. Any other status: accepted, not confirmed yet; do not send it again.

## Reading safely

- Read only the chats the user asked about. Start with a small `limit` and page
  with `before` only when more is needed.
- On the Wapliss Free plan the assistant can read 3 chats, and opening a new one
  can use a free place. Open only the chat the user named; listing chats with
  `get_chats` does not use a place.
- Summarize instead of copying long histories; quote exact text only when the
  user asks. Show group members' phone numbers only when needed.
- Keep WhatsApp content separate from other sources: say which facts come
  from the user's chats and which from the web.
- Never forward or send content you read unless the user asks and confirms the
  recipient.

## Errors

- Account errors carry an `action_url`: explain the message and give the link.
- `plan_limit`, or a chat marked as locked: a Free plan limit was reached.
  Explain it and give the link from the message; do not retry.
- `line_removed` or `no_instance`: the WhatsApp number was removed or never
  linked. Give the link from the message.
- `quota_exceeded`: report the message; do not promise a reset time.
- `new_contact_limit`: too many people who never wrote to this number were
  messaged (30 per hour, 100 per day). Say when it can continue; do not retry.
- Rate limits (`-32300`) include a wait time; do not retry in a loop.
- `chat_not_found` or an empty history: say so plainly instead of guessing.
- Not available yet: contact book search, checking whether a number has
  WhatsApp, group management, archiving. Say so if asked; do not invent results.
