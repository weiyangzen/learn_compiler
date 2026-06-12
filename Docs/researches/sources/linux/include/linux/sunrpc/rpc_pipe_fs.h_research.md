# Research: sources/linux/include/linux/sunrpc/rpc_pipe_fs.h

## Purpose
Defines rpc_pipefs directory, pipe, message, inode, notifier, and cache-directory interfaces for kernel-to-user SUNRPC upcalls.

## Important APIs/data structures
`rpc_pipe_dir_head`, `rpc_pipe_dir_object`, `rpc_pipe_msg`, `rpc_pipe_ops`, `rpc_pipe`, and `rpc_inode` are central. APIs register pipefs notifiers, initialize per-net pipefs, create/remove client and cache dirs, create/destroy pipe data, queue upcalls, create pipe dentries, unlink pipes, and test inflight messages.

## Control flow
Kernel users create pipefs directories or pipes, queue `rpc_pipe_msg` upcalls, user space reads and writes through pipe ops, and teardown removes dentries and wakes or destroys pending messages. Notifiers signal mount and unmount events.

## Dependencies
Depends on VFS dentries/inodes/files, workqueues, list/spinlock/waitqueue primitives, net namespaces, superblocks, and cache details.

## Integration points
Used by GSS upcalls, SUNRPC caches, per-client rpc_pipefs directories, and user-space helpers such as gssd.

## Risks
Message lifetime, partial reads, inflight detection, and pipe teardown are race-prone. User-space daemon absence must be handled without indefinitely leaking queued upcalls.

## Test/build signals
rpc_pipefs mount/unmount, gssd upcall tests, cache dir creation/removal, netns teardown, and KASAN/lockdep checks around pipe queues are useful signals.
