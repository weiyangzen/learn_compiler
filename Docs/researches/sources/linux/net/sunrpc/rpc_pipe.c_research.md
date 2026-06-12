# Research: sources/linux/net/sunrpc/rpc_pipe.c

## Purpose
`rpc_pipe.c` implements the `rpc_pipefs` kernel filesystem used as a user space bridge for SunRPC services, especially GSS upcalls. It provides FIFO-like pipe files for kernel-to-user upcalls and user-to-kernel downcalls, client information files, cache directories, per-network-namespace superblock tracking, and mount/unmount notification hooks.

## Important APIs/Data Structures
- `struct rpc_pipe` stores pipe operations, queued messages, reader/writer counts, pipe length, timeout work, a spinlock, flags, and its dentry.
- `struct rpc_pipe_msg` is queued on `pipe`, moved to `in_upcall` while being read, and completed via the caller-provided `destroy_msg`.
- `struct rpc_inode` extends VFS inodes with `private`, `pipe`, and `waitq`.
- `struct rpc_pipe_dir_head` and `struct rpc_pipe_dir_object` let RPC clients attach pipefs objects before or after their parent directory exists.
- Exported pipe APIs include `rpc_queue_upcall`, `rpc_pipe_generic_upcall`, `rpc_mkpipe_data`, `rpc_mkpipe_dentry`, `rpc_unlink`, directory object helpers, client/cache directory helpers, and per-net superblock helpers.
- `rpc_pipe_fops`, `rpc_info_operations`, `s_ops`, and `rpc_pipe_fs_type` are the VFS integration points.

## Control Flow
Pipe data is allocated with `rpc_mkpipe_data`, attached to a pipefs dentry with `rpc_mkpipe_dentry`, then used by callers that queue messages through `rpc_queue_upcall`. If readers are present, the message is appended and waiters are woken. If no readers exist but `RPC_PIPE_WAIT_FOR_OPEN` is set, the message waits until open or until `RPC_UPCALL_TIMEOUT` fires and `rpc_timeout_upcall_queue` purges it.

Open and close operations update reader and writer counts under the inode lock. Reads move one queued message to `in_upcall`, invoke `ops->upcall`, and destroy the message once fully copied or failed. Writes call `ops->downcall`. `poll` reports readable data when a message is in progress or pending, and `FIONREAD` reports queued and partially read bytes.

Filesystem creation starts in `rpc_fs_get_tree`, which calls `rpc_fill_super`. The root is populated with service directories, a dummy `gssd` pipe is created for rpc.gssd liveness detection, and mount notifiers are called while `pipefs_sb_lock` protects `sunrpc_net.pipefs_sb`. `rpc_kill_sb` clears that pointer, emits unmount notifications, then releases the net reference.

## Dependencies
The file depends on Linux VFS/simplefs helpers, `fs_context`, dentries/inodes, wait queues, delayed work on `rpciod_workqueue`, `rpc_pipe_fs.h`, SunRPC cache file operations, per-net state from `netns.h`, and internal declarations from `sunrpc.h`.

## Integration Points
- GSS and cache code use the pipe APIs to queue upcalls and expose cache files under pipefs.
- RPC clients use `rpc_create_client_dir` and `rpc_remove_client_dir` for per-client directories and `info` files.
- Mount consumers subscribe with `rpc_pipefs_notifier_register`.
- `sunrpc_syms.c` calls `rpc_pipefs_init_net`, `register_rpc_pipefs`, `rpc_pipefs_exit_net`, and `unregister_rpc_pipefs`.
- `gssd_running` checks the dummy pipe's reader/writer counts to decide whether rpc.gssd is present.

## Risks
- Pipe message lifetime depends on strict list movement and exactly one `destroy_msg` call; close, timeout, read failure, and unlink paths all purge messages.
- `rpc_get_sb_net` intentionally returns with `pipefs_sb_lock` held, so callers must pair it with `rpc_put_sb_net`.
- Reader count transitions drive message purging and timeout behavior; missed wakeups or count imbalance can strand upcalls.
- Dentry and inode lifetime is delicate because `pipe->dentry` is a borrowed pointer cleared by recursive removal.
- Mount and unmount notifier callbacks run while pipefs state is being changed, so reentrancy and lock ordering matter.

## Test/Build Signals
- Build signals include successful compilation of VFS hooks, exported symbols, and `MODULE_ALIAS_FS("rpc_pipefs")`.
- Runtime smoke signals are successful `rpc_pipefs` mount, root population with service directories and dummy `gssd/clntXX` entries, readable client `info` files, and correct `poll`/`FIONREAD` behavior.
- Failure paths worth testing include readerless upcall timeout, unlink while files are open, failed directory population cleanup, and per-net mount/unmount notification sequencing.
