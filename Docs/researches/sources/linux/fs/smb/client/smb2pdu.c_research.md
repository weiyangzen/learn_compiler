# Research: sources/linux/fs/smb/client/smb2pdu.c

## Purpose
`smb2pdu.c` is the central SMB2/SMB3 protocol data unit implementation for the CIFS/SMB client. It constructs request PDUs, handles reconnect-sensitive setup, sends synchronous and asynchronous operations, parses responses, updates session/tree/file state, and bridges SMB2 protocol semantics into higher CIFS VFS and netfs workflows.

## Important APIs/Data Structures
- Public operation entry points include `SMB2_negotiate`, `SMB2_sess_setup`, `SMB2_logoff`, `SMB2_tcon`, `SMB2_tdis`, `SMB2_open`, `SMB2_ioctl`, `SMB2_close`, `SMB2_query_info`, `SMB2_read`, `SMB2_write`, `SMB2_query_directory`, `SMB2_set_*`, `SMB2_lock`, `SMB2_lease_break`, and `smb2_reconnect_server`.
- Initializer/free pairs such as `SMB2_open_init`/`SMB2_open_free`, `SMB2_ioctl_init`/`SMB2_ioctl_free`, `SMB2_close_init`/`SMB2_close_free`, `SMB2_query_info_init`/`SMB2_query_info_free`, `SMB2_query_directory_init`/`SMB2_query_directory_free`, and `SMB2_set_info_init`/`SMB2_set_info_free` allow callers and compound code to assemble reusable request vectors.
- `smb2_req_struct_sizes[]` maps SMB2 command numbers to expected request `StructureSize` values.
- `struct SMB2_sess_data` carries session setup state, SPNEGO/NTLMSSP buffers, selected auth step callback, previous session id, and request vectors.
- Create-context builders produce lease, durable handle, persistent handle, POSIX, timewarp, security descriptor, query-id, and EA contexts.
- Parser helpers include `smb2_parse_contexts`, `smb2_validate_iov`, `smb2_validate_and_copy_iov`, `posix_info_sid_size`, `posix_info_parse`, and `smb2_parse_query_directory`.

## Control Flow
Most operations follow a repeated pattern: choose a channel with `cifs_pick_channel`, initialize a request through `smb2_plain_req_init` or an operation-specific initializer, set encryption/signing flags, populate fixed fields and variable iov payloads, optionally mark replay with `smb2_set_replay`, send through `cifs_send_recv` or `cifs_call_async`, validate response offsets/lengths, copy protocol results into CIFS state, trace success/failure, free request/response buffers, and retry if `is_replayable_error` plus `smb2_should_replay` allows it.

Negotiation builds dialect lists and SMB 3.1.1 negotiate contexts for preauth integrity, encryption, netname, POSIX extension discovery, compression, and signing capabilities. It validates the returned dialect, updates `server->ops`/`server->vals`, records server sizes/capabilities/security mode, decodes security blobs, decodes negotiate contexts, and allocates AEAD crypto when encryption is negotiated.

Session setup is callback-driven. `SMB2_select_sec` chooses Kerberos or RawNTLMSSP; Kerberos uses an upcall key when enabled, while RawNTLMSSP performs negotiate and authenticate phases. Successful setup stores the session id/flags and calls the dialect-specific signing-key generator.

Reconnect flow is split between inline `smb2_reconnect` checks during request initialization and worker-based `smb2_reconnect_server`. It handles session renegotiation, session setup, tree reconnect, multichannel capability changes, server interface queries, persistent handle reopen, and returns `-EAGAIN` for handle-based operations that must be retried by higher layers with refreshed handles.

Read/write paths support synchronous helpers and async netfs callbacks. Async read and write construct SMB2 READ/WRITE requests, adjust credits, optionally use RDMA buffer descriptors under `CONFIG_CIFS_SMB_DIRECT`, dispatch through `cifs_call_async`, and complete netfs subrequests in callbacks after signature/status validation and credit return.

## Dependencies
- CIFS core state and helpers from `cifsglob.h`, `cifsproto.h`, `cifsacl.h`, `cifs_unicode.h`, `cifs_debug.h`, `cifs_spnego.h`, `cached_dir.h`, `compress.h`, and `fs_context.h`.
- SMB2 declarations and constants from `smb2proto.h`, `smb2glob.h`, `smb2pdu.h` indirectly, `../common/smbfsctl.h`, and `../common/smb2status.h`.
- Authentication helpers from `ntlmssp.h` and optional `CONFIG_CIFS_UPCALL`/`CONFIG_CIFS_DFS_UPCALL`.
- RDMA hooks from `smbdirect.h` when SMB Direct is enabled.
- Kernel VFS/netfs, crypto-relevant buffer handling, UUID, xattr, page, tracing, and task I/O accounting APIs.

## Integration Points
- The file exports the concrete SMB2/SMB3 operations declared by `smb2proto.h` and used by dialect operation tables referenced through `server->ops`.
- It depends on transport-layer send/receive and async MID handling implemented elsewhere, while request signing and response verification are delegated through transport helpers in `smb2transport.c`.
- It updates `TCP_Server_Info`, `cifs_ses`, `cifs_tcon`, `cifs_fid`, `cifs_search_info`, and netfs subrequest state, making it a bridge between protocol wire format and mount/file/inode behavior.
- Tracepoints from `trace.h` are emitted throughout negotiation, tree connect/disconnect, open, close, read, write, lock, query, notify, reconnect, and error paths.
- SMB Direct integration is optional and routes large eligible reads/writes through RDMA memory registration descriptors.

## Risks
- Response parsing is highly offset/length sensitive. Several helpers explicitly guard against integer overflow and out-of-frame pointers; any missing validation can become malformed-server memory corruption.
- Reconnect and replay logic is concurrency-heavy and touches sessions, channels, tcons, persistent handles, and credit accounting. Lock ordering and stale-handle handling are major correctness risks.
- Request iov ownership is nonuniform: some vectors are small CIFS buffers, some large buffers, some kmalloc contexts, and some caller-owned EA data. Incorrect free paths can leak or double free.
- Security behavior depends on dialect, guest/null session flags, signing, encryption, preauth integrity, and validate-negotiate rules. Small condition changes can weaken negotiation integrity or break interoperable mounts.
- Async read/write callbacks must return credits and terminate netfs subrequests exactly once; errors here can hang I/O or corrupt accounting.

## Test/Build Signals
- Build coverage should include `CONFIG_CIFS`, SMB2/SMB3 dialects, optional `CONFIG_CIFS_UPCALL`, `CONFIG_CIFS_DFS_UPCALL`, `CONFIG_CIFS_SMB_DIRECT`, and debug configs that expose key dumps or additional tracing.
- Runtime signals include successful mount negotiation, session setup with Kerberos and RawNTLMSSP, tree connect validation, create/open/close, directory enumeration, statfs/query-info, sync and async read/write, oplock/lease break acknowledgements, reconnect after network loss, and replay of transient errors.
- Negative tests should feed malformed response offsets/lengths for negotiate contexts, create contexts, query-info buffers, IOCTL output, directory entries, and POSIX info records.
- Interop-sensitive tests should cover encrypted shares, signing-required sessions, guest/null sessions, DFS shares, POSIX extensions, compression negotiation, durable/persistent handles, and multichannel capability changes.
