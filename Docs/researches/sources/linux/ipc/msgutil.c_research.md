# Research: sources/linux/ipc/msgutil.c

## Purpose
`msgutil.c` provides shared message-buffer utilities for System V messages and POSIX mqueues. It defines the initial IPC namespace object when either message facility is built, initializes the message allocation buckets, and implements message allocation, user copy-in/copy-out, checkpoint copy support, and freeing.

## Important APIs/Data Structures
Global objects are `DEFINE_SPINLOCK(mq_lock)` and `struct ipc_namespace init_ipc_ns`. Message payload storage is represented by the public `struct msg_msg` followed by optional chained `struct msg_msgseg` segments. `DATALEN_MSG` and `DATALEN_SEG` determine how much payload fits in the first allocation and follow-on segment pages. Exported helpers are `load_msg()`, `store_msg()`, `free_msg()`, and `copy_msg()`.

## Control Flow
`init_msg_buckets()` creates a `kmem_buckets` allocator for first message chunks during subsystem init. `alloc_msg()` allocates the first `msg_msg` with room for initial payload bytes, then allocates as many `msg_msgseg` chunks as needed for the remaining payload, yielding during long allocations. `load_msg()` allocates storage, copies bytes from userspace across the chunk chain, then runs the message LSM allocation hook. `store_msg()` copies bytes back to userspace in the same segmented order. `free_msg()` releases LSM state, the first allocation, and all chained segments. With checkpoint/restore enabled, `copy_msg()` copies an existing message into an already allocated destination message.

## Dependencies
This file depends on slab/bucket allocators, user-copy helpers, LSM message hooks, IPC namespace and user namespace symbols, scheduler yielding, and `util.h` declarations. It is built for both SysV IPC and POSIX mqueue configurations because both subsystems use `msg_msg` payloads.

## Integration Points
`mqueue.c` uses `load_msg()`, `store_msg()`, and `free_msg()` for POSIX queue send/receive. `msg.c` uses the same helpers for SysV `msgsnd`/`msgrcv` and `MSG_COPY`. `namespace.c`, sysctl files, and subsystem initialization rely on `init_ipc_ns` being available when IPC or mqueue functionality is configured.

## Risks
Segmented allocation must be unwound correctly on partial failure. User-copy failure after allocation must free all segments and return `-EFAULT`. LSM allocation occurs after payload copy; if it fails, the message must be freed. `copy_msg()` assumes the destination was prepared large enough and returns `-EINVAL` if not. Since mqueue and SysV IPC share the helpers, changes affect both ABIs.

## Test/Build Signals
Build signals include SysV-only, POSIX-mqueue-only, and combined configurations. Runtime tests should cover small messages fitting in the first chunk, large messages spanning multiple segments, copy-from-user and copy-to-user faults, LSM failure injection if available, `MSG_COPY` with checkpoint/restore, and balanced freeing under send/receive and queue destruction.
