# Research: sources/gcc/libgomp/config/linux/s390/futex.h

## Purpose
Supplies s390-specific futex syscall wrappers and spin-wait support for Linux libgomp synchronization.

## Important APIs/Data Structures
- `sys_futex0` uses `svc` with fixed registers to invoke `SYS_futex`.
- `futex_wait` and `futex_wake` retry after clearing private-futex flags on `-ENOSYS`.
- `cpu_relax` is a compiler barrier.

## Control Flow
- Register variables are loaded with futex parameters and passed through inline assembly.
- Wrapper functions perform one syscall and, if needed, downgrade from private to shared futex operations.

## Dependencies
- Includes `<sys/syscall.h>`.
- Reads and mutates Linux globals `gomp_futex_wait` and `gomp_futex_wake`.

## Integration Points
- Pulled in by `linux/wait.h` on s390 builds, thereby supporting mutexes, semaphores, ptrlocks, and barriers.

## Risks
- Architecture-specific register constraints are brittle and kernel-ABI dependent.
- No hardware pause instruction is used, so spinning remains a simple memory-pressure loop.

## Test/Build Signals
- Cross-build success for s390 validates the syscall stub shape.
- Runtime lock/barrier tests would reveal any futex error-sign convention mismatch.
