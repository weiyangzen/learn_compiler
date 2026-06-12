# Research: sources/linux/ipc/mqueue.c

## Purpose
`mqueue.c` implements Linux POSIX message queues as the `mqueue` filesystem plus syscall handlers for `mq_open`, `mq_unlink`, `mq_timedsend`, `mq_timedreceive`, `mq_notify`, and `mq_getsetattr`. It stores queues as inodes in an IPC-namespace-owned mount and manages message ordering, blocking send/receive, notification, accounting, and namespace lifecycle.

## Important APIs/Data Structures
`struct mqueue_inode_info` extends an inode with queue attributes, an rb-tree of priority buckets, wait queues, notification state, ucounts accounting, and memory usage. `struct posix_msg_tree_node` groups messages by priority in an rb-tree; `msg_tree_rightmost` lets receive find the highest priority quickly. `struct ext_wait_queue` represents sleeping senders/receivers and uses `STATE_NONE`/`STATE_READY` with release/acquire barriers. `struct mqueue_fs_context` carries IPC namespace mount context.

Important functions include `mq_init_ns()`, `mq_clear_sbinfo()`, `do_mq_open()`, `do_mq_timedsend()`, `do_mq_timedreceive()`, `do_mq_notify()`, and `do_mq_getsetattr()`. The file also defines mqueue inode, file, superblock, and filesystem operations.

## Control Flow
Initialization creates a slab cache, registers sysctls and the mqueue filesystem, initializes `mq_lock`, and creates the initial namespace mount. Queue creation goes through VFS lookup/create helpers, checks namespace queue count and RLIMIT_MSGQUEUE accounting, creates an inode, and persists the dentry. Sending allocates a `msg_msg`, then either directly hands it to a waiting receiver or inserts it into the priority tree; full queues block unless nonblocking. Receiving either pops the highest priority message, pulls a waiting sender into the queue, or sleeps until a sender supplies a message. Notification registration stores signal or netlink state and one-shot notification fires when the queue transitions from empty to nonempty with no synchronous receiver.

## Dependencies
This file depends on VFS/fs_context infrastructure, IPC namespace references, user namespace ownership, message helpers from `msgutil.c`, audit hooks, netlink for `SIGEV_THREAD`, signal delivery, ucounts/RLIMIT accounting, wait queues, hrtimer timeouts, rb-trees, and sysctl setup from `mq_sysctl.c` when configured.

## Integration Points
`namespace.c` calls `mq_init_ns()` for each IPC namespace and clears/free mounts during namespace teardown. The syscall table reaches the `SYSCALL_DEFINE*` handlers here. `/proc/sys/fs/mqueue` values from `mq_sysctl.c` set creation limits and defaults. `msgutil.c` supplies `load_msg()`, `store_msg()`, and `free_msg()`.

## Risks
The lockless wake paths are race-prone; correct `smp_store_release()`, acquire reads, and `wake_q_add_safe()` usage prevent stale data and task lifetime bugs. Queue accounting must roll back on creation failures. Notification ownership must be cleared on flush, removal, and one-shot delivery. Priority-tree consistency is guarded by warnings but corruption would affect message delivery order. The namespace mount can outlive tasks, so `mq_lock` protects namespace reference races.

## Test/Build Signals
Build coverage requires `CONFIG_POSIX_MQUEUE`; compat and time32 options add alternate syscall paths. Runtime tests should cover creation limits, RLIMIT_MSGQUEUE failure, priority ordering, blocking and timed send/receive, nonblocking `EAGAIN`, `mq_notify` with `SIGEV_SIGNAL`, `SIGEV_THREAD`, and unregister, queue file `read()` status output, namespace isolation, and teardown while queues are open.
