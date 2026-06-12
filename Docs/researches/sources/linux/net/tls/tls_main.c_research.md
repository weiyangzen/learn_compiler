# Research: sources/linux/net/tls/tls_main.c

## Purpose
This file is the main Linux kTLS ULP entry point for TCP sockets. It registers the `tls` TCP ULP, owns TLS context creation/destruction, builds protocol-operation overlays for base/software/hardware/TOE configurations, handles SOL_TLS setsockopt/getsockopt, exposes inet diag TLS info, initializes per-net TLS statistics, and coordinates cleanup across software, device, and TOE paths.

## Important APIs/data structures
- `tls_cipher_desc[]` maps UAPI cipher IDs to IV/key/salt/tag/record-sequence sizes, crypto API algorithm names, and offload eligibility. Static assertions verify UAPI structure layouts against TLS constants.
- `struct tls_context` is attached to `inet_csk(sk)->icsk_ulp_data` by `tls_ctx_create()` and records saved TCP proto callbacks, TX/RX crypto contexts, selected TX/RX configs, pending partial-send state, and policy bits such as `zerocopy_sendfile`, `rx_no_pad`, and `tx_max_payload_len`.
- `tls_prots[TLS_NUM_PROTS][TLS_NUM_CONFIG][TLS_NUM_CONFIG]` and `tls_proto_ops[...]` are per-IPv4/IPv6 matrices of cloned TCP proto/proto_ops with TLS-specific send, receive, close, poll, splice, hash, and unhash hooks.
- Public helpers in this file include `update_sk_prot()`, `wait_on_pending_writer()`, `tls_push_sg()`, `tls_process_cmsg()`, `tls_push_partial_record()`, `tls_free_partial_record()`, `tls_ctx_create()`, and `tls_ctx_free()`.

## Control flow
- Module init `tls_register()` registers per-net stats/proc support, initializes the TLS strparser workqueue and TLS device layer, then calls `tcp_register_ulp()` with `tcp_tls_ulp_ops`. Exit reverses those steps.
- ULP attach enters `tls_init()`: it builds cached proto/proto_ops overlays for the socket family, optionally allows TOE bypass, rejects non-established TCP sockets, allocates a TLS context, initializes base TX/RX configs, and swaps `sk->sk_prot` plus socket ops through `update_sk_prot()`.
- `do_tls_setsockopt_conf()` validates TLS version/cipher, copies UAPI crypto material, handles TLS 1.3 rekey updates, attempts device offload first, falls back to `tls_set_sw_offload()`, updates SNMP counters, arms RX strparser when needed, and updates the socket proto matrix entry.
- `tls_sk_proto_close()` waits for pending writers, flushes open records, releases TX/RX software or hardware resources, restores saved TCP proto and write-space callbacks, completes strparser teardown, calls the underlying TCP close, and frees the context if no hardware path still owns it.
- `tls_write_space()` dispatches to hardware or software TLS write-space handling, with a bypass while `tls_push_sg()` is splicing pages through lower TCP.

## Dependencies
- Depends on TCP internals (`tcp_sendmsg_locked`, `tcp_poll`, TCP ULP registration), inet diag, net namespaces, proc/SNMP MIB support, and UAPI TLS crypto structures from `<net/tls.h>`.
- Calls into sibling TLS files through `tls.h`: software offload (`tls_set_sw_offload`, `tls_sw_*`), strparser (`tls_strp_*`), device offload (`tls_device_*`), and TOE hooks (`tls_toe_*`).
- Configuration gates include `CONFIG_TLS_DEVICE`, `CONFIG_TLS_TOE`, and `CONFIG_PROC_FS` via functions declared elsewhere.

## Integration points
- User space reaches this file through `setsockopt(SOL_TCP, TCP_ULP, "tls")`, `setsockopt(SOL_TLS, TLS_TX/TLS_RX/...)`, `getsockopt(SOL_TLS, ...)`, CMSG `TLS_SET_RECORD_TYPE`, and inet diag TLS attributes.
- `tls_push_sg()` is the common egress bridge from encrypted TLS records back into TCP, preserving partial-send state when TCP returns short or negative sends.
- `build_protos()` and `build_proto_ops()` are the core integration seam with TCP, socket operations, kTLS software paths, device offload, and TOE record offload.

## Risks
- Proto/proto_ops overlays must be rebuilt when base TCP proto pointers change; stale overlays would misroute callbacks or miss TCP updates.
- Partial record state carries page references and socket memory charges; failure paths must call `tls_free_partial_record()` or complete `tls_push_partial_record()` to avoid leaks.
- Crypto info validation enforces matching TX/RX version and cipher; loosening that risks incompatible record parsing and nonce construction.
- Close and rekey paths combine socket locks, callback locks, RCU pointer updates, and async worker cleanup, so ordering errors can become use-after-free or missed wakeups.

## Test/build signals
- Build coverage should include `CONFIG_TLS`, `CONFIG_TLS_DEVICE`, `CONFIG_TLS_TOE`, IPv4/IPv6 TCP, and procfs/net namespace combinations.
- Runtime signals include `/proc/net/tls_stat`, inet diag TLS info, successful SOL_TLS get/set option round trips, TLS 1.2 and TLS 1.3 TX/RX setup, TLS 1.3 rekey success/error counters, and close while writes are pending.
