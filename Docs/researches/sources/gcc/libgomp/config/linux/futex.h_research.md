# Research: sources/gcc/libgomp/config/linux/futex.h

## Purpose
This header is the generic Linux futex syscall wrapper used on architectures that can call `syscall(SYS_futex, ...)` directly.

## Important APIs/Data Structures
It exports `futex_wait`, `futex_wake`, and `cpu_relax`, using global futex opcode variables `gomp_futex_wait` and `gomp_futex_wake`.

## Control Flow
Each futex helper issues the syscall, and if the kernel rejects the private-futex opcode with `ENOSYS`, the code clears `FUTEX_PRIVATE_FLAG` globally and retries. `cpu_relax` is a compiler barrier.

## Dependencies
It depends on `<unistd.h>`, `<sys/syscall.h>`, `errno`, and the visibility dance imposed by higher-level headers.

## Integration Points
This wrapper is the base synchronization primitive under Linux wait loops, barriers, and locks in libgomp.

## Risks
Changing the global futex opcode flags after an `ENOSYS` result affects all subsequent synchronization operations, so process-wide behavior changes at runtime based on the first failing syscall.

## Test/Build Signals
Signals include working futex-based wakeups on modern kernels and correct fallback to non-private futex operations on older ones.
