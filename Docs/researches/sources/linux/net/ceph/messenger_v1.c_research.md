# Research: sources/linux/net/ceph/messenger_v1.c

## Purpose

This file implements the original Ceph messenger protocol over TCP.  It handles msgr1 banner exchange, connect negotiation, authorizer challenge/retry handling, tags for messages/ACKs/keepalives, CRC/signature verification, partial socket I/O, message data transfer, and v1-specific revoke/reset behavior.

## Important APIs/Data Structures

- Public protocol hooks: `ceph_con_v1_try_read()`, `ceph_con_v1_try_write()`, `ceph_con_v1_revoke()`, `ceph_con_v1_revoke_incoming()`, `ceph_con_v1_opened()`, `ceph_con_v1_reset_session()`, and `ceph_con_v1_reset_protocol()`.
- Socket helpers: `ceph_tcp_recvmsg()`, `ceph_tcp_recvpage()`, `ceph_tcp_sendmsg()`, and `ceph_tcp_sendpage()`.
- Output staging uses `con->v1.out_kvec`, `out_kvec_left`, `out_kvec_bytes`, `out_kvec_cur`, `out_skip`, `out_more`, and `out_msg_done`.
- Input staging uses `con->v1.in_tag`, `in_base_pos`, `in_hdr`, `in_reply`, sparse-read temporary kvec state, and banner/connect buffers.
- Protocol control tags include message, ACK, keepalive, keepalive2, sequence exchange, close, and connect-result tags.
- It uses `struct ceph_msg_header`, `struct ceph_msg_footer` or old footer, `struct ceph_msg_connect`, and auth handshake buffers supplied by connection operations.

## Control Flow

Writing from `PREOPEN` moves the connection to `V1_BANNER`, queues the static Ceph banner plus encoded local address, prepares to read the peer banner, and opens the TCP socket.  Once `ceph_con_v1_try_read()` receives and validates the peer banner, it moves to `V1_CONNECT_MSG`, prepares a connect message with supported features, global sequence, connect sequence, protocol version based on peer type, and optional authorizer data.

`process_connect()` handles server replies.  Feature and protocol mismatches fault the connection.  Auth challenges append more authorizer data, bad authorizers trigger one retry, reset-session clears queued session sequence state and notifies the upper layer, retry-session/retry-global update sequence counters, and READY/SEQ transitions the connection to `OPEN`, records peer features, increments connect sequence, and prepares either final sequence ACK exchange or normal tag reading.

In open state, reading consumes one-byte tags.  Message tags read a header, verify header CRC and sequence, allocate or skip the incoming message, read front/middle/data/footer, verify CRCs and optional signatures, then dispatch through the shared messenger.  ACK and final SEQ tags discard sent or requeued messages.  Keepalive2 ACK updates `last_keepalive_ack`; close tags close the socket and mark the connection closed.

Writing drains staged kvecs, skip zeros for revoked messages, and message page data.  If open, it prioritizes keepalive, next outgoing message, and delayed ACKs.  Messages are emitted as tag, header, front, optional middle, page data, and footer.  Data CRC is accumulated page by page unless `NOCRC` is set.

## Dependencies

This file depends on shared messenger state and helpers from `messenger.c`, Ceph feature bits, auth callbacks in `struct ceph_connection_operations`, CRC32C, Linux socket send/recv APIs, page and bvec helpers, and Ceph protocol structures from the kernel Ceph headers.

## Integration Points

The shared worker in `messenger.c` calls the v1 read/write hooks based on the messenger mode.  `ceph_con_get_out_msg()`, `ceph_con_process_message()`, `ceph_con_in_msg_alloc()`, ACK discard helpers, address helpers, and data cursor helpers all come from the shared layer.  The monitor client uses v1 auth by sending `CEPH_MSG_AUTH` after opening the session; OSD and MDS clients use the same connection operation hooks for authorizers and dispatch.

## Risks

Partial I/O state is delicate: `in_base_pos` is used both as a byte offset and as a negative skip counter, while output kvec pointers are mutated as bytes are sent.  Sequence handling must reject gaps but tolerate old duplicate messages by skipping the payload.  Footer size depends on `CEPH_FEATURE_MSG_AUTH`, so feature negotiation must complete before message verification.  Revocation while a message is partly sent requires calculating the remaining bytes and zero-filling/skipping enough data to preserve stream framing.  Auth retry and session reset paths drop the mutex around callbacks and must revalidate state after reacquiring it.

## Test/Build Signals

Build coverage should include v1 protocol constants, old and authenticated footer structures, and optional sparse-read operation support.  Runtime validation should cover initial banner/connect negotiation, authorizer challenge and bad-authorizer retry, feature mismatch errors, reconnect after reset/retry tags, ACK discard behavior, keepalive2 timestamps, message CRC/signature failures, sparse reads, RX bounce mode, revoking an outgoing message at front/middle/data/footer positions, and incoming revocation while data is being received.
