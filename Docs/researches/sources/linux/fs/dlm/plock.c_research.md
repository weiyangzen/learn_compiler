# Research: sources/linux/fs/dlm/plock.c

## Purpose
This file bridges kernel/VFS POSIX file lock operations for DLM-backed filesystems to a userspace lock manager through the DLM plock misc device.

## Important APIs/Data Structures
`struct plock_op` represents one pending POSIX lock, unlock, cancel, or get operation and contains `struct dlm_plock_info`. `struct plock_async_data` stores copied async lock state and the VFS grant callback. Global `send_list` and `recv_list` hold operations moving to and from userspace. Exported APIs are `dlm_posix_lock()`, `dlm_posix_unlock()`, `dlm_posix_cancel()`, and `dlm_posix_get()`. Device operations are `dev_read()`, `dev_write()`, and `dev_poll()`.

## Control Flow
Kernel callers allocate a plock op, fill lockspace/file/range/owner fields, and enqueue it to `send_list`. Userspace reads one request from the misc device; non-close operations move to `recv_list` awaiting a reply. Userspace writes back a result, which is matched by full waiter fields for blocking locks or FIFO-like matching for non-waiting operations. Synchronous callers wait on `recv_wq`; async callers receive completion through the copied `lm_grant` callback. Unlock first updates local VFS locks, then sends the distributed unlock.

## Dependencies
It depends on Linux file-lock APIs, miscdevice registration, poll/waitqueue primitives, DLM lockspace lookup, `linux/dlm_plock.h` ABI structures, and DLM tracepoints.

## Integration Points
Filesystems using DLM call the exported POSIX lock helpers. A userspace daemon consumes `/dev` plock requests and supplies results. `main.c` registers and unregisters this subsystem through `dlm_plock_init()` and `dlm_plock_exit()`.

## Risks
The protocol relies on userspace returning matching responses; missing replies can block waiters. Cancellation is fully supported for async NFS-style requests but limited for some synchronous wait cases. Local VFS lock bookkeeping can fail under memory pressure after a distributed grant, leaving the filesystem lock authoritative and local state imperfect. Exit warns if send or receive lists are nonempty.

## Test/Build Signals
Build signals include miscdevice and file-lock API compatibility. Runtime signals include successful `/dev` registration, userspace daemon read/write protocol version matching, blocking lock cancellation behavior, async callback delivery, no lingering `send_list`/`recv_list` entries at exit, and correct `F_GETLK` conflict translation including remote negative PIDs.
