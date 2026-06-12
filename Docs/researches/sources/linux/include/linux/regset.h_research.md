# Research: sources/linux/include/linux/regset.h

## Purpose
This header defines the generic user register-set interface used by ptrace, core dumps, and architecture code to expose user-mode machine state. It also provides buffer-copy helpers for aligned register data transfer.

## Important APIs/Data Structures
`struct membuf` and helpers `membuf_zero()`, `membuf_write()`, `membuf_at()`, and `membuf_store()` manage bounded kernel buffers. Function typedefs define active, get, set, and writeback callbacks. `struct user_regset` describes one register set, and `struct user_regset_view` groups regsets for an ABI. APIs include `task_user_regset_view()`, `user_regset_copyin()`, `user_regset_copyin_ignore()`, `regset_get()`, `regset_get_alloc()`, `copy_regset_to_user()`, and `copy_regset_from_user()`.

## Control Flow
Architecture code provides regset arrays and callbacks. Core users select a view for a task, copy data out through `regset_get` callbacks into kernel or user buffers, and copy data in through `set` callbacks after validating user access. `user_regset_copyin()` advances position/count and either copies from a kernel buffer or user pointer for a requested byte range.

## Dependencies
The header depends on compiler annotations, kernel types, BUG checks, user access helpers, ELF note constants through macro use, and architecture-specific implementations of `task_user_regset_view()`.

## Integration Points
It integrates with ptrace register access, ELF core note generation, signal or context-switch writeback paths on architectures with lazy register windows, and compatibility ABI views.

## Risks
Regset callbacks are called only under strict task-state assumptions; violating stopped/traced/inactive requirements can expose scrambled state. Position and count alignment are caller responsibilities. User copy failures must propagate `-EFAULT`.

## Test/Build Signals
Build signals include architecture regset definitions compiling with the generic structures. Runtime signals include ptrace register read/write tests, core dump note validation, compat ABI regset views, and fault-injection for user copy failures.
