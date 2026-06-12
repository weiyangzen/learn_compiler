# Research: sources/linux/fs/afs/fsclient.c

## Purpose
`fsclient.c` contains the AFS fileserver RPC client stubs. It encodes AFS FS requests, allocates rxrpc call objects, incrementally decodes replies, and fills `afs_operation` status/callback/volume/ACL/data fields for higher-level VFS logic.

## Important APIs and data structures
- XDR helpers decode `AFSFid`, `AFSFetchStatus`, `AFSCallBack`, `AFSVolSync`, and `AFSFetchVolumeStatus`, and encode `AFS_StoreStatus`.
- RPC issue functions include `afs_fs_fetch_status`, `afs_fs_fetch_data`, create/mkdir/remove/link/symlink/rename/store/setattr/get volume status/lock/callback/capability/inline bulk status/ACL helpers.
- `struct afs_call_type` instances describe each RPC name, operation code, delivery function, completion hook, async receive hook, and destructor.
- Fetch-data delivery writes directly into a `netfs_io_subrequest` iterator and updates transferred bytes.

## Control flow
Most simple RPCs allocate a flat call with fixed request/reply sizes, marshal opcode/FID/name/status arguments in network byte order, attach a trace FID, and call `afs_make_op_call()`. Delivery functions either transfer the full flat reply then decode status/callback/volsync, or run a state machine with `call->unmarshall` for variable-sized replies such as fetch data, volume status, capabilities, inline bulk status, and ACLs.

Fetch data chooses `FS.FetchData64` when the server has 64-bit support, otherwise `FS.FetchData`, extracts returned length, streams data into the netfs subrequest, discards excess, decodes metadata, and marks EOF. Store data and setattr similarly switch to 64-bit variants when needed. Inline bulk status decodes arrays for `op->file[0]`, `op->file[1]`, and `op->more_files`, and marks servers/volumes as not supporting ibulk on `RX_INVALID_OPERATION`.

## Dependencies
This file depends on `internal.h`, `afs_fs.h`, `xdr_fs.h`, Linux netfs, rxrpc call helpers, endian conversion, and operation/call management. It is the AFS-protocol counterpart to YFS client stubs and is selected by `fs_operation.c` when the target server is not using YFS or no YFS hook exists.

## Integration points
Directory and inode code consume returned statuses and callbacks through `afs_vnode_commit_status()`. File reads use fetch-data stubs via `afs_fetch_data_operation`. File writes and setattr use store-data/store-status stubs. Locking uses set/extend/release lock stubs and completion timestamps. Probing uses `afs_fs_get_capabilities()` with completion delivered to `fs_probe.c`. ACL/xattr/security paths use fetch/store ACL helpers.

## Risks
XDR size/count validation is critical; bad status records produce protocol errors and dump diagnostics. Variable-length strings and ACLs must enforce maximum sizes and padding. Fetch data must handle servers returning shorter or longer data than requested. 32-bit versus 64-bit operation selection depends on probe-maintained server flags. InlineBulkStatus has compatibility handling for older OpenAFS bugs and unsupported-operation fallback.

## Test/build signals
Build signals include every `afs_fs_*` symbol referenced by operation tables. Runtime signals include successful status fetch, data fetch/store for files above and below 4GB boundaries, create/remove/link/symlink/rename metadata updates, lock RPC completion scheduling extensions, GetCapabilities probes setting capabilities, InlineBulkStatus fallback on unsupported servers, and protocol-error traces on malformed replies.
