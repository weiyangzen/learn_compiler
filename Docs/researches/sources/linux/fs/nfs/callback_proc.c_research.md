# Research: sources/linux/fs/nfs/callback_proc.c

## Purpose
`callback_proc.c` implements the semantics of NFSv4 callback operations after XDR decoding. It handles delegation callbacks, pNFS layout recalls and device notifications, NFSv4.1 sequence/slot management, recall-any/recall-slot pressure, lock notifications, and optional NFSv4.2 offload completion.

## Important APIs/Data Structures
- Delegation callbacks: `nfs4_callback_getattr()` and `nfs4_callback_recall()`.
- pNFS callbacks: `nfs4_callback_layoutrecall()` and `nfs4_callback_devicenotify()`.
- Session/backchannel callbacks: `nfs4_callback_sequence()`, `validate_seqid()`, and `referring_call_exists()`.
- Pressure callbacks: `nfs4_callback_recallany()` and `nfs4_callback_recallslot()`.
- Lock/copy callbacks: `nfs4_callback_notify_lock()` and, under `CONFIG_NFS_V4_2`, `nfs4_callback_offload()`.
- Helper lookups find delegated or layout inodes across `clp->cl_superblocks` under RCU and return active superblock/inode references.

## Control Flow
1. GETATTR validates a session/client, finds the delegated inode by filehandle, verifies a write delegation, and returns change, size, and time attributes requested by the callback bitmap.
2. RECALL finds the delegation inode and queues asynchronous delegation return through `nfs_async_inode_return_delegation()`.
3. LAYOUTRECALL finds a layout by stateid or filehandle, commits layout state, checks recall sequencing, marks matching layout segments for return, or initiates bulk layout destruction for FSID/all recalls.
4. DEVICE_NOTIFY groups notifications by layout driver and deletes matching deviceids from the pNFS cache.
5. SEQUENCE finds the client by session id/address, validates the backchannel slot and sequence id, rejects unsupported cached replies, waits for referring forechannel calls, locks the callback slot, and installs `cps->clp`/`cps->slot`.
6. RECALL_ANY expires unused delegation types, recalls pNFS file layouts, and schedules the state manager for flexfile read/RW recall masks.
7. RECALL_SLOT reduces the forechannel target highest slot id and notifies the server state machinery.
8. NOTIFY_LOCK wakes waiters only when the decoded owner string is valid; OFFLOAD completes or stores async copy state by stateid.

## Dependencies
- Delegation APIs from `delegation.h`, especially inode lookup and delegation return helpers.
- pNFS layout APIs for layout header refs, stateid checks, layout segment return, bulk destroy, layoutcommit, and deviceid deletion.
- NFSv4 session and slot-table helpers from `nfs4session.h`.
- NFS client state-manager flags and scheduling from `nfs4_fs.h` / internal NFS code.
- RCU, spinlocks, inode refcounting, wait queues, and tracepoints in `nfs4trace.h`.

## Integration Points
- Invoked from `callback_xdr.c` via the `callback_ops` dispatch table.
- Delegation recall paths feed into `delegation.c`, which performs actual state recovery and DELEGRETURN RPCs.
- Layout recall/device notifications feed into pNFS layout drivers and deviceid caches.
- SEQUENCE is the gate that attaches a v4.1+ callback to a session and enables subsequent operations in the same compound to act on `cps->clp`.

## Risks
- Callback handlers frequently return protocol status codes rather than Linux errno; wrong translation can mislead servers and trigger retries or state loss.
- RCU traversal over superblocks/layouts/delegations depends on active-superblock acquisition before returning inodes. Missed `nfs_sb_deactive()` or `nfs_iput_and_deactive()` would leak active references.
- The backchannel duplicate request cache is not implemented; cached reply requests are rejected with protocol errors, as documented in `validate_seqid()`.
- Layout recall sequencing is sensitive to stateid seqids and referring calls. Returning DELAY versus OLD_STATEID/NOMATCHING_LAYOUT changes server recovery behavior.
- `nfs4_callback_offload()` assumes `cps->clp` is valid; malformed compounds that bypass sequence should be rejected by preprocessing before reaching it.

## Test/Build Signals
- Build with NFSv4.1 and pNFS enabled; also build with `CONFIG_NFS_V4_2` for offload callback coverage.
- Protocol tests should cover CB_SEQUENCE ordering/replay/cachethis cases, delegation GETATTR/RECALL, file and bulk LAYOUTRECALL, DEVICE_NOTIFY delete/change, RECALL_ANY masks, RECALL_SLOT, and invalid session/client paths.
- Tracepoints include callback getattr, recall, layoutrecall, sequence, and offload events.
