# Research: sources/linux/net/rds/tcp_send.c

## Purpose
This file maps RDS message transmission onto TCP sockets. It corks TCP around RDS transmit batches, sends RDS headers and scatterlist payload pages, records TCP sequence numbers for message acknowledgment, and handles TCP write-space callbacks.

## Important APIs and Data Structures
- `rds_tcp_xmit_path_prepare()` and `rds_tcp_xmit_path_complete()` enable and disable TCP corking around a path transmit loop.
- `rds_tcp_xmit()` implements transport `xmit` for RDS data messages.
- `rds_tcp_is_acked()` compares a message's recorded TCP end sequence against `snd_una`.
- `rds_tcp_write_space()` is the installed TCP write-space callback and ACK retire hook.
- `struct rds_tcp_connection` stores `t_last_sent_nxt`, `t_last_expected_una`, and `t_last_seen_una` for info export and ACK tracking.

## Control Flow
When RDS begins sending a message with header offset zero, `rds_tcp_xmit()` snapshots TCP `write_seq`, computes `rm->m_ack_seq` as the last TCP byte of the RDS header plus payload, marks `RDS_MSG_HAS_ACK_SEQ`, and flags retransmitted headers if needed. It sends remaining header bytes with `kernel_sendmsg()`, then sends payload scatterlist entries with `sock_sendmsg()` using `MSG_SPLICE_PAGES`, `MSG_DONTWAIT`, and `MSG_NOSIGNAL`, setting `MSG_MORE` before the final segment. Partial sends return the byte count so `send.c` can update offsets.

If TCP returns `-EAGAIN`, the function treats it as no progress and relies on write-space callbacks. Other send errors drop the RDS path if it is still up. `rds_tcp_write_space()` reads `snd_una`, drops acknowledged RDS messages through `rds_send_path_drop_acked()`, queues send work when enough send buffer is free, calls the original TCP callback, and re-sets `SOCK_NOSPACE` so future TCP ACKs continue to notify RDS.

## Dependencies
The file depends on Linux TCP send APIs, page-backed iterators, RDS core send queue handling in `send.c`, TCP callback installation in `tcp.c`, and shared state from `tcp.h`.

## Integration Points
`rds_tcp_transport.xmit`, `.xmit_path_prepare`, and `.xmit_path_complete` are implemented here. TCP write-space callbacks become RDS ACK processing events, which retire retransmit-queue entries and wake sockets waiting for send-buffer space.

## Risks
ACK tracking depends on correct 32-bit TCP sequence wrap comparisons and on setting `RDS_MSG_HAS_ACK_SEQ` before ACK processing can inspect a message. `SOCK_NOSPACE` is deliberately forced for ACK notifications, which is subtle and easy to break if TCP callback behavior changes. Partial send accounting must stay consistent with `send.c` offsets.

## Test and Build Signals
Tests should exercise partial header sends, multi-page payload sends, send-buffer-full retries, retransmitted messages, TCP sequence wrap cases, and ACK retirement via `snd_una`. Counters `tcp_write_space_calls` and `tcp_sndbuf_full` are useful runtime signals.
