# Research: sources/linux/fs/coda/upcall.c

## Purpose
This file implements Coda kernel-to-Venus upcalls and Venus-to-kernel downcalls. It serializes VFS operations into Coda protocol packets, queues them through `venus_comm`, waits for replies when needed, and applies cache invalidations sent by Venus.

## Important APIs/Data Structures
- `union inputArgs` and `union outputArgs` are the shared Coda protocol packet buffers.
- `struct upc_req` tracks one queued request, including opcode, unique ID, sizes, flags, data buffer, and sleep queue.
- `alloc_upcall()` fills common packet header fields: opcode, PID, process group, and fsuid in the initial namespaces.
- Public `venus_*()` helpers cover rootfid, getattr/setattr, lookup, open/close, create/remove/rename, link/symlink, readlink, fsync, access, pioctl, statfs, and access intent.

## Control Flow
Each `venus_*()` wrapper allocates a request buffer, fills operation-specific fields and inline names or payloads, calls `coda_upcall()`, copies selected reply fields back to the caller on success, and frees the buffer for synchronous requests.

`coda_upcall()` locks `venus_comm`, verifies Venus is alive, assigns a unique sequence number, enqueues the request on `vc_pending`, wakes Venus, and either returns immediately for async requests or waits in `coda_waitfor_upcall()`. The wait path blocks most signals initially, optionally unblocks after `coda_timeout`, and sends a `CODA_SIGNAL` async request if the syscall is interrupted after Venus has read the request.

`coda_downcall()` handles Venus invalidation messages such as flush, purge user, zap file/dir, purge fid, and replace fid. It validates packet sizes, locates affected inodes, clears Coda caches, marks inode flags, prunes aliases, or replaces FIDs.

## Dependencies
The file depends on Coda protocol structs, `venus_comm` queue state from `coda_psdev.h`, cache helpers from `coda_cache.h`, inode/FID lookup helpers, Linux signal handling, user-copy routines, and VFS statfs/inode APIs.

## Integration Points
VFS operation files call `venus_*()` functions to delegate authoritative filesystem state to Venus. `psdev.c` delivers queued packets to Venus and routes replies or downcalls back here. Cache invalidation hooks integrate with Coda dentry and inode cache management.

## Risks
Packet sizing and inline string offsets are security-sensitive because Venus and userspace buffers share ABI layouts. Signal interruption has several states: before read, after read, after reply, and Venus shutdown; regressions can leak requests or return restartable syscalls incorrectly. Async `CODA_ACCESS_INTENT` finalizers transfer buffer ownership on success, so freeing rules must remain exact.

## Test/Build Signals
Useful validation includes exercising all major VFS operations through a running Venus daemon, forced signal interruption of blocked upcalls, Venus shutdown during pending requests, invalid downcall sizes, cache invalidation callbacks, pioctl buffer bounds, and access-intent fallback on `-EOPNOTSUPP`.
