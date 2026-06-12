# Research: sources/linux/tools/perf/trace/beauty/kcmp.c

## Purpose
Formats `kcmp` syscall type and file-index arguments for perf trace.

## Important APIs/Data Structures
Uses `syscall_arg__scnprintf_kcmp_idx`, `kcmp__scnprintf_type`, generated `kcmp_type_array.c`, `KCMP_FILE`, and `pid__scnprintf_fd`.

## Control Flow
For index arguments, it reads the syscall `type` argument. Non-`KCMP_FILE` types print the raw long value; file comparisons resolve the fd against pid1 or pid2 depending on argument index. Type formatting is a strarray lookup with numeric fallback.

## Dependencies
Depends on `uapi/linux/kcmp.h`, `machine.h`, perf pid/fd formatting helpers, and generated type arrays.

## Integration Points
Used by perf trace when decoding `kcmp(pid1, pid2, type, idx1, idx2)` arguments.

## Risks
Correct fd annotation depends on argument indexes and pid extraction matching the syscall ABI. Unsupported or new comparison types fall back numerically.

## Test/Build Signals
Build signal is generated `kcmp_type_array.c` compiling. Runtime signal is file-comparison indexes displayed as pid-relative fds.
