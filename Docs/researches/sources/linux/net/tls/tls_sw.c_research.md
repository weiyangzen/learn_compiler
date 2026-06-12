# Research: sources/linux/net/tls/tls_sw.c

## Purpose
This file implements kTLS software offload for TX and RX. It encrypts outgoing TLS records, decrypts incoming records framed by `tls_strp.c`, handles TLS 1.2/TLS 1.3 record formatting, async crypto, zero-copy receive where possible, BPF sockmap interactions, splice/read_sock support, key updates, and software context allocation/release.

## Important APIs/data structures
- `struct tls_sw_context_tx` owns TX AEAD state, open record, encrypted record list, async wait state, TX work item, and scheduling bitmask.
- `struct tls_sw_context_rx` owns RX AEAD state, strparser, decrypted `rx_list`, async-hold queue, reader serialization state, zero-copy capability, and key-update flag.
- `struct tls_rec` carries plaintext/encrypted `sk_msg` scatterlists, AEAD request, AAD/IV/content-type storage, TX flags, and readiness state.
- Key functions include `tls_sw_sendmsg()`, `tls_sw_recvmsg()`, `tls_sw_splice_read()`, `tls_sw_read_sock()`, `tls_sw_sock_is_readable()`, `tls_rx_msg_size()`, `tls_rx_msg_ready()`, `tls_sw_strparser_arm()`, `tls_update_rx_zc_capable()`, `init_prot_info()`, and `tls_set_sw_offload()`.

## Control flow
- TX starts in `tls_sw_sendmsg()`, which serializes with `ctx->tx_lock`, then `tls_sw_sendmsg_locked()` fills or creates an open record, allocates encrypted scatterlist space, copies/splices/zero-copies plaintext, runs BPF verdicts, and pushes full or end-of-record data into encryption.
- `tls_push_record()` finalizes record scatterlists, adds TLS 1.3 inner content type when needed, builds AAD and TLS header, submits AEAD encryption through `tls_do_encryption()`, queues the record, advances TX record sequence, and calls `tls_tx_records()` when ready.
- Async encryption completion marks records ready and schedules `tx_work_handler()`, which later pushes encrypted scatterlists to TCP through `tls_push_sg()`.
- RX waits for a strparser record via `tls_rx_rec_wait()`, decrypts device-offloaded records first if applicable, otherwise uses `tls_decrypt_sg()`/crypto AEAD, handles TLS 1.3 padding/content type, advances RX sequence numbers, queues partial or async records, and copies or zero-copies data to user buffers.
- Cleanup functions wait for async crypto, flush pending TX records, stop the strparser, restore callbacks, purge RX queues, and free AEAD/context allocations.

## Dependencies
- Uses the kernel crypto AEAD API, scatterlists, `sk_msg`, skb helpers, TCP send/receive helpers, socket wait queues, BPF sockmap/sk_psock hooks, and TLS helpers/macros from `tls.h`/`<net/tls.h>`.
- Relies on `tls_main.c` for context/proto setup and `tls_strp.c` for receive framing.
- Calls into device offload helpers for decrypted-status checks, resync notification, and HW RX fallback.

## Integration points
- Installed into socket proto/proto_ops matrices by `tls_main.c` for software TX/RX configurations.
- `tls_data_ready()` replaces the underlying socket data-ready callback and feeds the strparser before waking the original reader.
- BPF integration occurs on TX verdict (`sk_psock_msg_verdict`, redirects/drops) and RX strparser handoff (`sk_psock_tls_strp_read`, `sk_msg_recvmsg`).
- User-facing behavior appears through sendmsg/recvmsg/splice/read_sock, CMSG `TLS_GET_RECORD_TYPE`, `SCM_INQ`-like message accounting via TLS flags, and TLS rekey socket options.

## Risks
- AEAD async completion shares state with synchronous send/recv paths; pending counters, completion waits, and record-list ordering must remain consistent.
- TLS 1.3 zero-copy is only safe when no padding/non-data inner type is encountered; the code retries without ZC on violations and increments diagnostic counters.
- Partial records and scatterlist ring wrapping are subtle, especially for TLS 1.3 content-type chaining and BPF data-pop verdicts.
- Reader serialization prevents concurrent RX consumers from corrupting parser/list state; bypassing it would race `rx_list`, strparser anchor, and async holds.
- Any mismatch in `init_prot_info()` sizes or cipher descriptor metadata affects header parsing, nonce/AAD construction, and record bounds checks.

## Test/build signals
- Build with software-only TLS, TLS device enabled, BPF sockmap enabled, and splice/sendpage support.
- TX tests should cover small sends, `MSG_MORE`, `MSG_EOR`, `MSG_SPLICE_PAGES`, zero-copy, partial TCP sends, async crypto, BPF pass/drop/redirect, and close while records are pending.
- RX tests should cover TLS 1.2 and TLS 1.3, padding/no-pad policy, non-data records, key-update handshake records, `MSG_PEEK`, `MSG_WAITALL`, splice/read_sock, device-decrypted fallback, async decrypt, and invalid record headers/auth failures.
