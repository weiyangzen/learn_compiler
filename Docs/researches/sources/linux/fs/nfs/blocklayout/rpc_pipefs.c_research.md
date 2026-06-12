# Research: sources/linux/fs/nfs/blocklayout/rpc_pipefs.c

## Purpose
`rpc_pipefs.c` provides the userspace upcall channel used by the pNFS block layout driver to resolve simple block-volume signatures into a kernel `dev_t`. It also registers and unregisters a per-network-namespace `blocklayout` pipe in rpc_pipefs.

## Important APIs/Data Structures
- `bl_resolve_deviceid()` is the core resolver: it serializes a simple volume into a `BL_DEVICE_MOUNT` message, queues it on `nn->bl_device_pipe`, waits on `nn->bl_wq`, and returns `MKDEV(reply->major, reply->minor)` on success.
- `nfs4_encode_simple()` XDR-encodes a single simple volume with its signatures.
- `bl_pipe_downcall()` receives a `struct bl_dev_msg` reply from userspace into `nn->bl_mount_reply`.
- `bl_pipe_destroy_msg()` wakes the waiter if pipefs destroys a queued message with an error.
- `bl_upcall_ops` binds generic rpc_pipefs upcall handling with the block-layout downcall and destroy callbacks.
- `bl_init_pipefs()` and `bl_cleanup_pipefs()` register notifier and pernet operations for pipe lifecycle management.

## Control Flow
1. Per-net initialization creates `nn->bl_device_pipe`, initializes `bl_mutex` and waitqueue, and registers the pipe if rpc_pipefs is already mounted.
2. `bl_resolve_deviceid()` takes `bl_mutex`, adjusts the encoded length for a single volume, allocates a pipe message, queues it, sleeps uninterruptibly, and reads `nn->bl_mount_reply`.
3. A userspace daemon writes a fixed-size `struct bl_dev_msg`; `bl_pipe_downcall()` copies it and wakes waiters.
4. rpc_pipefs mount/umount events call the notifier, which creates or unlinks the `nfs/blocklayout` pipe dentry.
5. Cleanup unregisters the notifier, unregisters the pernet subsystem, unlinks pipefs entries, and destroys pipe data.

## Dependencies
- SUNRPC rpc_pipefs APIs: `rpc_mkpipe_data()`, `rpc_queue_upcall()`, `rpc_mkpipe_dentry()`, `rpc_unlink()`, and notifier registration.
- NFS network namespace state in `struct nfs_net`, including `bl_mutex`, `bl_wq`, `bl_mount_reply`, and `bl_device_pipe`.
- pNFS block-layout message formats from `blocklayout.h`, including `BL_DEVICE_MOUNT`, `BL_DEVICE_REQUEST_PROC`, `bl_pipe_msg`, and `bl_msg_hdr`.
- Linux module and per-network-namespace lifecycle APIs.

## Integration Points
- `dev.c` calls `bl_resolve_deviceid()` when parsing simple block volumes.
- The pipe appears below the NFS rpc_pipefs directory as `blocklayout`, where a userspace helper can service device-resolution requests.
- Pipefs mount/umount notification keeps the per-net pipe visible only when rpc_pipefs exists.

## Risks
- The wait in `bl_resolve_deviceid()` is uninterruptible and has no explicit timeout in this file; a lost userspace response relies on pipe destruction or external wakeup paths.
- Only one outstanding request per network namespace is supported because `nn->bl_mount_reply` and the waitqueue are serialized by `bl_mutex`.
- `b->simple.len` is mutated by adding four bytes for the single-volume wrapper, so repeated use of the same temporary volume object would corrupt length accounting.
- Userspace replies are trusted after size check; a stale or mismatched reply could map to the wrong `dev_t` if daemon protocol ordering is broken.

## Test/Build Signals
- Build coverage requires the block-layout driver and rpc_pipefs support.
- Runtime tests should mount rpc_pipefs, verify the `blocklayout` pipe is created, service a simple-volume upcall, and confirm `dev_t` resolution.
- Negative tests should cover missing pipefs, daemon errors, malformed downcall sizes, and pipe destruction while a resolver sleeps.
