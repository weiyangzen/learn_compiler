# Research: sources/linux/net/tls/tls_strp.c

## Purpose
This file implements the kTLS receive-side stream parser. It turns the TCP byte stream into complete TLS record skbs, supports zero-copy anchoring over TCP receive queues, falls back to copying when queues are short or mixed device-decryption status appears, and notifies the TLS RX path when a full record is ready.

## Important APIs/data structures
- `struct tls_strparser` tracks the lower socket, an `anchor` skb, current `strp_msg` length/offset state, record content mark, copy-mode state, mixed-decrypted detection, `msg_ready`, `stopped`, and deferred work.
- Exported helpers include `tls_strp_abort_strp()`, `tls_strp_msg_detach()`, `tls_strp_msg_cow()`, `tls_strp_msg_hold()`, `tls_strp_msg_load()`, `tls_strp_check_rcv()`, `tls_strp_data_ready()`, `tls_strp_msg_done()`, `tls_strp_stop()`, `tls_strp_init()`, `tls_strp_done()`, `__tls_strp_done()`, `tls_strp_dev_init()`, and `tls_strp_dev_exit()`.
- `tls_strp_wq` is a dedicated ordered workqueue used when parsing must run from process context or retry after memory pressure.

## Control flow
- Data-ready callbacks call `tls_strp_data_ready()`. If the socket is owned by user context, work is queued; otherwise parsing is attempted immediately through `tls_strp_check_rcv()`.
- `tls_strp_read_sock()` checks `tcp_inq()`, anchors the current TCP receive queue when enough bytes are present, calls `tls_rx_msg_size()` to derive the record length, validates queue continuity/decryption homogeneity, or switches to copy mode when needed.
- Copy mode allocates page frags in the anchor, uses `tcp_read_sock()` and `tls_strp_copyin()` to fill them, handles over-read trimming after header parsing, and sets `msg_ready` once the full record is present.
- `tls_strp_msg_load()` stamps `strp_msg` and `tls_msg` metadata into the anchor before the TLS RX path decrypts it. `tls_strp_msg_done()` consumes bytes from TCP or flushes copied frags, resets parser state, and immediately tries to parse another record.

## Dependencies
- Relies on TCP receive helpers (`tcp_inq`, `tcp_recv_skb`, `tcp_read_sock`, `tcp_read_done`) and skb fragment/frag_list mechanics.
- Calls `tls_rx_msg_size()` and `tls_rx_msg_ready()` implemented in `tls_sw.c`.
- Device offload support influences `mixed_decrypted`, `tls_strp_msg_detach()`, and skb `decrypted` status under `CONFIG_TLS_DEVICE`.

## Integration points
- `tls_sw_strparser_arm()` installs the TLS data-ready wrapper so incoming TCP data feeds this parser.
- `tls_sw_recvmsg()`, splice, and read_sock paths use `tls_strp_msg_ready()`, `tls_strp_msg(ctx)`, `tls_strp_msg_load()`, and `tls_strp_msg_done()` to consume framed records.
- Device RX offload can detach or copy the anchor so decrypted hardware-owned input becomes a normal output skb.

## Risks
- The anchor skb intentionally borrows or copies TCP receive queue data; misuse after `tls_strp_msg_done()` can reference invalidated data.
- Queue validation is critical: duplicate TCP data, out-of-order queue content, or mixed decrypted/encrypted skb state must force copy mode.
- Memory allocation failure during copy mode queues work and can delay receives; incorrect state reset would stall the connection.
- `tls_strp_abort_strp()` stores a positive socket error by negating the negative errno, so callers must pass negative errors.

## Test/build signals
- Receive tests should cover fragmented TLS headers, short receive windows, full records already in TCP queue, mixed device-decrypted skb chains, `MSG_PEEK`, splice/read_sock consumers, and memory-pressure fallback.
- Build combinations should cover `CONFIG_TLS_DEVICE` enabled and disabled because detach/copy semantics differ.
- Error tests should verify invalid TLS header sizes abort the parser and surface socket errors to poll/recv.
