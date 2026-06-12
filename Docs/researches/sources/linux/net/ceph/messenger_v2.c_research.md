# Research: sources/linux/net/ceph/messenger_v2.c

## Purpose

This file implements Ceph messenger v2 framing and transport semantics.  It supports banner and feature negotiation, auth exchange, HMAC authentication signatures, CRC and secure AES-GCM connection modes, client identity/session reconnect, frame preamble/control/tail processing, keepalive and ACK frames, message send/receive state machines, sparse reads, and v2-specific revoke/reset cleanup.

## Important APIs/Data Structures

- Public protocol hooks: `ceph_con_v2_try_read()`, `ceph_con_v2_try_write()`, `ceph_con_v2_revoke()`, `ceph_con_v2_revoke_incoming()`, `ceph_con_v2_opened()`, `ceph_con_v2_reset_session()`, and `ceph_con_v2_reset_protocol()`.
- Frame tags include hello, auth request/reply/done/signature, client/server ident, reconnect, retry, reset, wait, message, keepalive2, keepalive2 ACK, and ACK.
- Input state constants `IN_S_*` drive preamble, control, secure control remainder, data, encrypted pages, sparse data, epilogue, and skip handling.
- Output state constants `OUT_S_*` drive data queueing, encrypted page queueing, zero-fill for revoke, message finish, and next-work selection.
- `struct ceph_frame_desc` describes frame tag, segment count, segment lengths, and alignment.
- Cryptographic state in `con->v2` includes HMAC key state, AES-GCM transform/request, input/output nonces, encrypted page vectors, signing kvecs, and per-connection temporary buffers.

## Control Flow

Writing from `PREOPEN` bumps `global_seq`, increments `connect_seq` when reconnecting an existing session, prepares to read the v2 banner prefix, queues the local v2 banner with supported/required msgr2 features, and opens the TCP socket.  Reading the peer banner validates the banner string and feature compatibility, then queues a HELLO frame.  HELLO validates peer type and learns the client address as observed by the peer if needed, then prepares an auth request through connection operations.

Auth proceeds through AUTH_REPLY_MORE/AUTH_REQUEST_MORE loops or AUTH_BAD_METHOD failure.  AUTH_DONE passes server payload to the upper-layer auth handler, receives session key and connection secret, sets up HMAC and optionally AES-GCM, sends an auth signature, verifies the peer's signature over the signed transcript, and then sends either CLIENT_IDENT for a new session or SESSION_RECONNECT for an existing one.

Session connect consumes SERVER_IDENT, verifies peer address and RADOS features, records peer identity, global sequence, feature set, and server cookie, clears temporary signing buffers, and enters `OPEN`.  Reconnect consumes reconnect-ok/retry/retry-global/reset frames; reconnect-ok discards requeued messages through the acknowledged sequence and reopens the session, retry frames update sequence counters and resend reconnect, and reset clears session state and notifies the upper layer before falling back to client identification.

Frame reads use a populated `iov_iter`.  Preambles are CRC-checked in plain mode or decrypted and authenticated in secure mode.  Plain controls verify a control CRC; secure controls can be inline or split into an encrypted remainder.  Message headers are converted from `ceph_msg_header2` to legacy `ceph_msg_header`, ACK sequence is applied, the incoming message is allocated or skipped, and the tail is read either directly in plain mode or into encrypted page vectors for secure mode.  Epilogue handling verifies plain CRCs or decrypts/authenticates secure tails before dispatching the message.

Writes populate an output iterator with keepalive, message, or ACK work.  Plain messages emit preamble/control CRC, front/middle bytes, page data, and epilogue CRCs.  Secure messages encrypt the full tail into temporary pages because the kernel AEAD API is not streamed here, then queue encrypted pages.  TCP corking is enabled while draining output iterators.

## Dependencies

This file depends on shared messenger data cursors, message allocation, ACK discard, socket connection, zero page, and work scheduling from `messenger.c`; address encoding/decoding from `decode.c`; Ceph auth callbacks; crypto APIs for HMAC-SHA256 and AES-GCM AEAD; scatterlist/page-vector helpers; CRC32C; TCP corking; and kernel socket send/recv iov_iter paths.

## Integration Points

The shared connection worker selects these hooks when the client is configured for msgr2.  `mon_client.c` supplies v2 auth callbacks (`get_auth_request`, `handle_auth_reply_more`, `handle_auth_done`, and `handle_auth_bad_method`) and relies on v2 session establishment before subscriptions and generic monitor requests proceed.  Monmap decoding selects msgr2 addresses via `ceph_decode_entity_addrvec()`, and v2 identity frames encode entity addresses via `ceph_encode_entity_addr()`.

## Risks

The implementation combines protocol state, partial socket I/O, and cryptography, so state mismatches can leave the connection stuck or cause integrity failures.  Secure mode allocates pages for the entire encrypted tail and scatterlists for message data, making large messages sensitive to memory pressure.  Nonce management must advance exactly once per encrypted unit, including skipped secure messages.  Transcript signing depends on preserving the right kvecs until signatures are exchanged and clearing them after session establishment.  Revocation is intentionally limited in secure mode because the tail is already encrypted; plain-mode revoke must recompute CRCs with zero-filled residual bytes and maintain valid framing.  Several callbacks temporarily drop `con->mutex`, so state is rechecked and `-EAGAIN` is used when the connection changed under the callback.

## Test/Build Signals

Build signals include availability of kernel crypto AEAD/HMAC helpers, scatterlist APIs, page-vector helpers, and msgr2 protocol constants.  Runtime validation should exercise CRC mode and secure mode, auth-none and auth-x style key paths, banner feature mismatch, bad auth method, auth reply-more loops, signature mismatch, client-ident and reconnect paths, reconnect retry/global retry/session reset, ACK discard from message headers and ACK frames, keepalive2 ACK timestamps, sparse reads, RX bounce mode, secure tail decryption, skipped old messages, and revocation of outgoing and incoming plain-mode messages at each state.
