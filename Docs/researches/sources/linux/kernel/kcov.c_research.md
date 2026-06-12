# Research: sources/linux/kernel/kcov.c

## Purpose
`kcov.c` implements kernel coverage collection for fuzzing: per-task PC or comparison tracing through compiler sanitizer callbacks, a debugfs control file, mmaped coverage buffers, and remote coverage collection for kernel threads and softirqs.

## Important APIs/Data Structures
- `struct kcov` is the per-open debugfs descriptor with refcount, mode, buffer, owner task, remote state, and sequence number.
- `struct kcov_remote` maps remote handles to `struct kcov` instances.
- `struct kcov_percpu_data` stores per-CPU IRQ coverage areas and saved task coverage state for softirq nesting.
- Sanitizer callbacks include `__sanitizer_cov_trace_pc()` and comparison callbacks such as `__sanitizer_cov_trace_cmp*()` and `__sanitizer_cov_trace_switch()`.
- User ABI is implemented by `kcov_ioctl()` for `KCOV_INIT_TRACE`, `KCOV_ENABLE`, `KCOV_DISABLE`, and `KCOV_REMOTE_ENABLE`.
- Remote collection is controlled by exported `kcov_remote_start()`, `kcov_remote_stop()`, and `kcov_common_handle()`.

## Control Flow
Userspace opens `/sys/kernel/debug/kcov`, initializes a buffer with `KCOV_INIT_TRACE`, mmaps it, and enables PC or comparison mode. `kcov_start()` caches the buffer, size, mode, and sequence in `task_struct`, after which compiler callbacks append PCs or comparison records to the shared buffer. `KCOV_DISABLE` clears the current task and returns the descriptor to init state.

Remote mode registers handles in `kcov_remote_map`. Annotated kernel code calls `kcov_remote_start(handle)`, which finds the matching descriptor, obtains a task or per-CPU temporary area, resets the count, and starts coverage on the current task or softirq context. `kcov_remote_stop()` stops tracing, sequence-checks against disable races, merges temporary coverage into the user-visible buffer with `kcov_move_area()`, and recycles the temporary area.

## Dependencies
- Compiler sanitizer coverage instrumentation and optional comparison instrumentation.
- Debugfs, mmap/vmalloc page insertion, task exit/init hooks, refcounts, spinlocks, local locks, hash tables, and per-CPU allocation.
- KASLR offset handling for canonicalized PCs.
- KMSAN unpoisoning for recycled remote-area list nodes.

## Integration Points
- Fuzzers such as syzkaller interact with the debugfs file and mmaped buffers.
- Kernel subsystems annotate background coverage regions through remote handles.
- Task fork/exit paths call `kcov_task_init()` and `kcov_task_exit()`.
- `device_initcall(kcov_init)` allocates per-CPU IRQ areas and creates the debugfs file.

## Risks
- Coverage callbacks run in highly sensitive contexts and must avoid recursion, invalid task state, and interrupt pollution.
- Buffer count updates must happen with barriers so userspace never sees a new count before corresponding entries are visible.
- Remote start/stop uses both global and per-CPU locking; lock order is documented to avoid deadlocks with descriptor locking.
- Sequence checks are required because userspace can disable a descriptor while a remote section is active.
- Incorrect handle validation could let unrelated users merge coverage streams.

## Test/Build Signals
- `CONFIG_KCOV_SELFTEST` runs an init-time interrupt-filter smoke test.
- Debugfs file creation at `kcov_init()` is the primary runtime availability signal.
- User-visible ioctl errors validate state-machine misuse, invalid buffer sizes, unsupported comparison mode, and invalid remote handles.
- Compiler/link build validates sanitizer callback symbol availability.
