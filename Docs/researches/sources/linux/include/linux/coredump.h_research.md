# Research: sources/linux/include/linux/coredump.h

## Purpose
Declares coredump metadata, output helpers, ratelimited reporting macros, and the top-level `vfs_coredump()` entry point.

## Important APIs/Data Structures
Under `CONFIG_COREDUMP`, `struct core_vma_metadata` records VMA ranges, flags, dump size, page offset, and file pointer. `struct coredump_params` carries signal info, output file, limits, mm flags, CPU, write positions, VMA metadata, and pid state. APIs include `dump_skip_to()`, `dump_skip()`, `dump_emit()`, `dump_align()`, `dump_user_range()`, `vfs_coredump()`, `core_file_note_size_limit`, and `validate_coredump_safety()` when sysctl support is enabled.

## Control Flow
Crash/signaling paths call `vfs_coredump()`, which coordinates format-specific dumping through helpers that emit data, skip holes, align output, and copy user ranges. Reporting macros include task TGID and command name in ratelimited log messages.

## Dependencies
The header depends on kernel types, MM/VMA types, files, signal info, `current`, printk levels, and `TASK_COMM_LEN`. Configuration gates real declarations versus no-op stubs.

## Integration Points
ELF and other coredump format code use `coredump_params` and dump helpers. Signal delivery invokes `vfs_coredump()`, while sysctl code can call `validate_coredump_safety()`.

## Risks
Coredump code handles failing tasks and user memory, so partial writes, limits, file offsets, and skipped ranges must be precise. Logging must remain ratelimited. Stub behavior for `CONFIG_COREDUMP=n` must allow callers to compile without side effects.

## Test/Build Signals
Build with `CONFIG_COREDUMP` and without it, and with sysctl enabled. Runtime signals include correct core file size/format, proper handling of `RLIMIT_CORE`, sparse/skipped ranges, user range copy failures, and expected ratelimited failure reports.
