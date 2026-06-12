# Research: sources/linux/include/linux/io_uring.h

## Purpose
This header exposes lightweight task and file lifecycle hooks for the kernel io_uring subsystem. It lets generic task, fork, and file-exit paths interact with io_uring without requiring callers to know internal io_uring details.

## Important APIs/Data Structures
When `CONFIG_IO_URING` is enabled, declarations include `__io_uring_cancel()`, `__io_uring_free()`, `io_uring_unreg_ringfd()`, `io_uring_get_opcode()`, `io_is_uring_fops()`, and `__io_uring_fork()`. Inline wrappers are `io_uring_files_cancel()`, `io_uring_task_cancel()`, `io_uring_free()`, and `io_uring_fork()`. Disabled builds provide no-op or harmless default stubs.

## Control Flow
Task/file teardown paths call `io_uring_files_cancel()` for file-scoped cancellation and `io_uring_task_cancel()` for broader task cancellation. Both check `current->io_uring` before invoking the core cancel path. `io_uring_free(tsk)` frees io_uring task state only if `tsk->io_uring` or `tsk->io_uring_restrict` is present. Fork handling calls into `__io_uring_fork()` only for restricted contexts.

## Dependencies
The header includes `linux/sched.h`, `linux/xarray.h`, and the UAPI `linux/io_uring.h`. It relies on `task_struct` members such as `io_uring` and `io_uring_restrict` provided by scheduler/task definitions.

## Integration Points
Scheduler, fork/exit, file cleanup, and descriptor management code use these hooks. Filesystem or file code can query `io_is_uring_fops()` to identify io_uring file operations, and diagnostics can map opcodes through `io_uring_get_opcode()`.

## Risks
Callers must use the wrappers rather than direct core calls so disabled builds compile and unnecessary work is avoided. The stubs return empty strings, false, or zero, so code must not treat those as proof that io_uring was active.

## Test/Build Signals
The primary build signal is clean compilation with `CONFIG_IO_URING=y` and `CONFIG_IO_URING=n`. Runtime tests should cover task exit, file cancellation, fork with restrictions, and fops detection for io_uring files.
