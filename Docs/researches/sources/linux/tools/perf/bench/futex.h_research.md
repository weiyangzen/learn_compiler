# Research: sources/linux/tools/perf/bench/futex.h

## Purpose
This header provides a small futex syscall wrapper library and shared option structure for perf futex benchmarks.

## Important APIs/Data Structures
- `struct bench_futex_parameters` centralizes common benchmark options such as thread count, private/shared mode, runtime, wake/requeue counts, PI mode, and bucket count.
- `futex_syscall()` and `futex_syscall_nr_requeue()` wrap `SYS_futex` argument layouts.
- Operation wrappers include `futex_wait`, `futex_wake`, `futex_lock_pi`, `futex_unlock_pi`, `futex_cmp_requeue`, `futex_wait_requeue_pi`, and `futex_cmp_requeue_pi`.
- Declares `futex_set_nbuckets_param()` and `futex_print_nbuckets()`.

## Control Flow
All inline wrappers immediately invoke the futex syscall with the requested operation ORed with caller-provided flags, such as `FUTEX_PRIVATE_FLAG`. Requeue wrappers use the alternate syscall argument layout where the fourth argument is an integer requeue count instead of a timeout pointer.

## Dependencies
The header depends on Linux futex UAPI, `SYS_futex`, standard integer types, `unistd.h`, and syscall support.

## Integration Points
All futex benchmark files include this header to share syscall wrappers and option fields. `futex.c` implements the declared bucket helpers.

## Risks
The wrappers expose raw syscall return values and leave errno interpretation to callers; several benchmarks must handle that carefully. The API is intentionally thin and does not hide PI/requeue semantic differences. Misusing `opflags` can change private/shared futex behavior.

## Test/Build Signals
Build signal is successful inclusion by all futex benchmarks. Runtime signals include correct wait/wake/requeue/PI behavior under private and shared futex modes.
