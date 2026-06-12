# Research: sources/linux/fs/nfsd/nfs4callback.c

## Purpose
`nfs4callback.c` implements the server-side NFSv4 callback client used by NFSD to call back into NFS clients. It builds the callback RPC program, encodes and decodes callback COMPOUND messages, maintains NFSv4.1 backchannel sequence slots, probes callback reachability, and queues callback work for delegation recall, layout recall, lock notification, offload notification, recall-any, and callback GETATTR.

## Important APIs and Data Structures
- `struct nfs4_cb_compound_hdr` tracks callback COMPOUND encoding state: callback identifier, minor version, number of encoded operations, and decoded compound status.
- `nfs_cb_errtbl` and `nfs_cb_stat_to_errno()` translate NFS callback status values into Linux error codes while leaving unknown NFSv4 errors available for higher-level recovery.
- XDR helpers encode callback protocol pieces: `encode_nfs_fh4()`, `encode_stateid4()`, `encode_sessionid4()`, `encode_cb_compound4args()`, and operation encoders for `CB_RECALL`, `CB_RECALL_ANY`, `CB_GETATTR`, `CB_SEQUENCE`, `CB_LAYOUTRECALL`, `CB_NOTIFY_LOCK`, and `CB_OFFLOAD`.
- `nfs4_cb_procedures[]` is the callback RPC procedure table. It maps NFSD callback op indexes to `rpc_procinfo` entries with encoder, decoder, size, and name metadata.
- `struct nfsd_net_cb` is the per-network-namespace wrapper around the callback RPC program, version table, stats, and procedure counters.
- `struct nfsd4_callback` is initialized by `nfsd4_init_cb()` and later queued by `nfsd4_run_cb()`. The file expects operation-specific owners to embed this object and provide `struct nfsd4_callback_ops`.

## Control Flow
- Callback message construction starts with an encoder such as `nfs4_xdr_enc_cb_recall()`, `nfs4_xdr_enc_cb_getattr()`, or `nfs4_xdr_enc_cb_offload()`. Each encoder emits a `CB_COMPOUND`, optionally emits `CB_SEQUENCE` for minor versions greater than zero, emits the requested callback operation, then patches the final operation count with `encode_cb_nops()`.
- Callback replies are decoded in the matching `nfs4_xdr_dec_cb_*()` functions. They first decode the compound header, then decode and validate `CB_SEQUENCE` for NFSv4.1+, then decode the status of the requested operation. `CB_GETATTR` additionally decodes attribute bitmaps and file attributes into `struct nfs4_cb_fattr`.
- `setup_callback_client()` creates an `rpc_clnt` for the callback channel. NFSv4.0 uses the client-supplied callback address, program, ident, and RPC auth flavor. NFSv4.1+ uses the session backchannel transport, session callback program, and session callback security data.
- `nfsd4_probe_callback()` marks callback state unknown, requests callback update processing, and queues the null callback. The synchronous variant flushes the per-client callback workqueue.
- `nfsd4_run_cb()` increments an in-flight counter and queues work on `cl_callback_wq`. `nfsd4_run_cb_work()` serializes callback client updates, prepares operation-specific state, and launches `rpc_call_async()`.
- `nfsd4_cb_prepare()`, `nfsd4_cb_done()`, and `nfsd4_cb_release()` are the common async RPC hooks. They manage backchannel slots, sequence error handling, callback status propagation, restart/requeue decisions, and final callback destruction.
- `nfsd4_process_cb_update()` tears down stale callback clients, finds an available NFSv4.1 backchannel connection if needed, and installs a new callback RPC client. The comments make clear that serialization is intentionally delegated to the per-client callback workqueue.

## Dependencies
- Linux SUNRPC client and transport APIs: `rpc_create()`, `rpc_call_async()`, `rpc_shutdown_client()`, `rpc_sleep_on()`, `rpc_wake_up_next()`, and backchannel transport flags.
- NFSD state and session types from `state.h`, `netns.h`, `xdr4cb.h`, `xdr4.h`, and generated NFSv4 XDR helpers.
- Workqueue, atomic, wait-variable, spinlock, credential, and RCU primitives for lifecycle and concurrency control.
- Conditional pNFS support under `CONFIG_NFSD_PNFS` for `CB_LAYOUTRECALL`.

## Integration Points
- Delegation, layout, lock, and copy/offload code call `nfsd4_init_cb()` and `nfsd4_run_cb()` to schedule callbacks.
- NFSv4.1 session code provides `cl_cb_session`, `se_cb_slot_avail`, `se_cb_seq_nr`, `se_cb_highest_slot`, and backchannel connection records consumed by this file.
- Per-netns NFSD startup/shutdown calls `nfsd_net_cb_init()` and `nfsd_net_cb_shutdown()` to allocate and free the callback RPC program.
- Client teardown calls `nfsd4_shutdown_callback()` to set the kill bit, queue a final update, flush the callback workqueue, and wait for in-flight callbacks.
- Callback result handling feeds back into client callback state (`NFSD4_CB_UP`, `NFSD4_CB_DOWN`, `NFSD4_CB_FAULT`) used by state management and recovery policy.

## Risks
- Backchannel slot and sequence handling is sensitive: `SEQ_MISORDERED`, `BADSLOT`, missing replies, and target-highest-slot changes can force callback fault state or callback requeue.
- The callback client is updated without broad locking and relies on single-threaded execution of `cl_callback_wq`; moving work to a multi-threaded queue would invalidate that assumption.
- NFSv4.0 and NFSv4.1 callback setup share high-level flow but use different transports, credentials, and callback identities, so version-specific fixes must not collapse those paths.
- Reply-size and XDR validation failures return `-EIO` or callback status errors that higher layers may interpret as recall failure, callback channel failure, or recovery triggers.
- Credentials differ by minor version: v4.0 uses machine credentials and principal selection; v4.1+ constructs kernel credentials from session callback security fields.

## Test and Build Signals
- Build coverage requires `CONFIG_NFSD`, and pNFS callback layout paths require `CONFIG_NFSD_PNFS`.
- Useful runtime signals are tracepoints such as `trace_nfsd_cb_queue`, `trace_nfsd_cb_rpc_prepare`, `trace_nfsd_cb_rpc_done`, `trace_nfsd_cb_seq_status`, `trace_nfsd_cb_setup`, and `trace_nfsd_cb_new_state`.
- Functional validation should include NFSv4 delegation recall, callback probe behavior, NFSv4.1 session backchannel callbacks, callback client replacement, and callback teardown during client expiry.
- pNFS builds should exercise `CB_LAYOUTRECALL`; NFSv4.2 copy-offload builds should exercise `CB_OFFLOAD`; lock tests should cover `CB_NOTIFY_LOCK`.
