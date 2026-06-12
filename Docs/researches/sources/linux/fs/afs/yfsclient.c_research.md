# Research: sources/linux/fs/afs/yfsclient.c

## Purpose
This file implements YFS file-server client stubs for kAFS. It encodes YFS requests, decodes YFS status/callback/volume-sync replies, and issues YFS variants of file data, directory, metadata, ACL, volume-status, lock, and rename operations through the shared AFS operation framework.

## Important APIs/Data Structures
- XDR helpers encode/decode `YFSFid`, u32/u64 values, padded strings, store-status records, YFS times, fetch-status blocks, callbacks, volume-sync records, and volume-status records.
- Fetch/store data entry points include `yfs_fs_fetch_data()` and `yfs_fs_store_data()` families used by netfs read/writeback paths.
- Namespace mutation entry points include `yfs_fs_create_file()`, `yfs_fs_make_dir()`, `yfs_fs_remove_file()`, `yfs_fs_remove_file2()`, `yfs_fs_remove_dir()`, `yfs_fs_link()`, `yfs_fs_symlink()`, and rename variants.
- Metadata and status entry points include operations for fetch/store status, volume status, callback handling, lock operations, and ACL operations.
- `struct afs_call_type` instances define each RPC's name, opcode, delivery function, optional done/downgrade handler, async receive hook, and destructor.

## Control Flow
Most exported RPC functions allocate a flat call sized from the exact YFS request/reply XDR structures, encode opcode, RPC flags, FIDs, names, offsets, lengths, and store-status data, verify the encoded request length with `yfs_check_req()`, set the call FID for tracing, and submit the call with `afs_make_op_call()`. Reply delivery functions generally transfer the full reply into `call->buffer`, walk a `const __be32 *` cursor through decoded fields, and populate the current `afs_operation`'s vnode status/callback/volsync slots.

Data fetch has a staged delivery state machine because file bytes stream directly into the netfs subrequest iterator before trailing metadata is decoded. Store and metadata operations return updated vnode status and volume sync records, allowing `afs_vnode_commit_status()` in higher-level operation success handlers.

Several operations prefer newer YFS calls but downgrade when the server reports an invalid opcode. `yfs_fs_remove_file()` first tries `RemoveFile2` unless `AFS_SERVER_FL_NO_RM2` is set. Rename uses Replace/NoReplace/Exchange variants and marks `AFS_SERVER_FL_NO_RENAME2` on unsupported responses so later operations use the older `YFS.Rename` path.

## Dependencies
The file depends on `internal.h`, AFS operation/call infrastructure, `afs_fs.h`, shared AFS XDR directory/status definitions, `protocol_yfs.h`, netfs iterators for fetch data, Linux time/uid/gid conversion helpers, byte-order helpers, and server capability flags stored on `struct afs_server`.

## Integration Points
Operation tables in other AFS files select YFS RPC callbacks when a server is YFS-capable. The writeback path in `write.c` uses `yfs_fs_store_data`; read paths use `yfs_fs_fetch_data`; xattr handlers use YFS opaque ACL fetch/store calls. Vnode status, callbacks, and volume sync decoded here feed common AFS cache coherency and metadata commit code.

## Risks
Request-size calculation must exactly match encoding; `yfs_check_req()` only logs over/underflow. YFS time conversion handles signed 100ns timestamps and is sensitive on 32-bit architectures. Status decoding treats unknown file types as protocol errors and logs raw status records. Downgrade flags are server-wide, so misclassifying transient aborts as unsupported opcodes could reduce functionality until server state is refreshed. Streaming fetch delivery must correctly handle short data, excess data discard, EOF flags, and metadata after payload.

## Test/Build Signals
Build signals include YFS protocol structure compatibility and all call-type symbols referenced by operation tables. Runtime validation should cover YFS reads/writes, metadata updates, create/remove/link/symlink/rename variants, downgrade from unsupported `RemoveFile2` and rename2 operations, ACL fetch/store, volume status decoding, large offsets/sizes, signed timestamp conversion, and malformed status/endpoint replies provoking protocol errors.
