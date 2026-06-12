# Research: sources/linux/arch/x86/kernel/ioport.c

## Purpose
Implements the x86 `ioperm()` and `iopl()` interfaces using the task I/O-permission bitmap rather than raw CPU IOPL state. It manages per-thread bitmap allocation, copy-on-write sharing across fork, TSS update triggering, and privilege checks for granting or revoking access to I/O ports.

## Important APIs/Data Structures
- `io_bitmap_share()` and `io_bitmap_exit()` manage bitmap lifetime across fork/exit using reference counting.
- `ksys_ioperm()` is the real implementation behind the `ioperm` syscall and edits the current thread's I/O bitmap.
- `task_update_io_bitmap()` synchronizes thread flags and, when necessary, invalidates the TSS bitmap so return-to-user code refreshes it.
- `SYSCALL_DEFINE1(iopl)` emulates the historical IOPL interface by enabling or disabling full-port access through the bitmap path.
- Global `io_bitmap_sequence` forces a TSS refresh when the current task's bitmap changes.

## Control Flow
When a thread first requests access via `ioperm()`, the code checks bounds and privilege, lazily allocates a fully denied bitmap, and then either edits it in place or clones it if it was shared from a fork. The requested bit range is cleared to grant access or set to revoke access, the maximum active word is recomputed to determine whether the bitmap can be dropped entirely, and a monotonically increasing sequence number forces the return-to-user path to refresh the TSS copy. `iopl()` is implemented as a coarser toggle: levels 0-2 mean no extra access, level 3 means full access subject to `CAP_SYS_RAWIO` and lockdown checks. Without `CONFIG_X86_IOPL_IOPERM`, the syscalls degrade to `-ENOSYS`.

## Dependencies
Depends on capability and lockdown checks, x86 TSS/I/O-bitmap helpers, thread flags, generic syscall plumbing, and the `struct io_bitmap` definition from `<asm/io_bitmap.h>`.

## Integration Points
This file is the architecture backend for user-space port I/O permission management. The exit-to-user path elsewhere in x86 entry code consumes the thread flags and sequence numbers it updates to install the correct bitmap into the CPU TSS.

## Risks
The semantics intentionally avoid using CPU IOPL because that would also hand user space `CLI`/`STI`, so any regression that reintroduces raw IOPL semantics would be dangerous. Bitmap sharing and delayed TSS update also require careful lifetime management to avoid stale permissions or dangling shared bitmaps.

## Test/Build Signals
Build signals are whether `CONFIG_X86_IOPL_IOPERM` exposes real syscalls or `-ENOSYS` stubs. Runtime signals include correct privilege enforcement, proper inheritance across fork, and visible TSS updates when user threads change port access permissions.
