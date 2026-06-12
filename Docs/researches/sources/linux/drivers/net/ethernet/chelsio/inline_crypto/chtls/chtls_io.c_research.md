# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_io.c

## Purpose
This file implements CHTLS socket I/O. It replaces TCP send/receive behavior for offloaded sockets, builds OFLD and TLSTX work requests, manages WR credits and TX queues, handles TLS record framing, copies user data into skbs/pages, returns RX credits, and exposes plaintext receive semantics.

## Important APIs/Data Structures
- `chtls_sendmsg()` queues plaintext or TLS records into `csk->txq`.
- `chtls_push_frames()` consumes queued skbs, emits flow-control WRs, builds TX/TLSTX data WRs, accounts credits, and sends through L2T.
- `chtls_recvmsg()` receives normal offloaded TCP data; `chtls_pt_recvmsg()` receives decrypted TLS record data and returns TLS record-type control messages.
- `send_tx_flowc_wr()` sends flow-control parameters before first data.
- `make_tlstx_data_wr()`, `tls_copy_ivs()`, and `tls_copy_tx_key()` prepare TLS hardware TX requests.

## Control Flow
Send begins by locking the socket, validating connection state, selecting plain or TLS record skbs, copying user data into linear data or page frags, tracking TLS record type and bytes left, finalizing full skbs, and pushing when cork/Nagle/MSG_MORE rules allow. `chtls_push_frames()` ensures the initial FLOWC WR is sent, checks available credits, wraps data with the correct WR header, updates `snd_nxt`, enqueues the skb on the outstanding WR list, and sends it through `cxgb4_l2t_send()`.

Receive waits for data in `sk_receive_queue`, handles urgent data, copies payload to the user iterator, frees consumed skbs, and returns RX credits. In TLS RX mode, completion-header skbs carry record type metadata and payload skbs are copied separately, with `TLS_GET_RECORD_TYPE` cmsg support.

## Dependencies
The file depends on Linux socket send/receive helpers, TCP cork/Nagle state, skb/page-frag APIs, busy polling, TLS cmsg constants, Chelsio work-request formats, L2T sends, and CHTLS key/TCB helpers.

## Integration Points
`chtls_main.c` installs `chtls_sendmsg()`, `chtls_recvmsg()`, and `chtls_splice_eof()` into cloned TCP protocol ops. `chtls_cm.c` feeds receive queues from CPL handlers and calls `chtls_push_frames()` from close/ACK paths. `chtls_hw.c` programs keys consumed by TLSTX WRs.

## Risks
WR credit accounting is central; mismatched credits can stall TX or free skbs too early. TLS TX mutates skb headers and fragment counts to add IVs and key memory reads, so failure paths must undo temporary frag changes. Send paths combine socket locking, memory waiting, page reuse, splice pages, and corking. Receive paths must keep `copied_seq`, hardware RX credits, TLS header/payload pairing, and urgent data consistent.

## Test/Build Signals
Important tests include plain TCP send/receive over CHTLS, TLS TX with data/handshake/alert record types, TLS RX cmsg record type delivery, large records crossing MFS boundaries, MSG_MORE/cork behavior, splice sends, nonblocking send/receive, and recovery after FW ACK credit returns.
