# Research: sources/gcc/libgomp/config/linux/alpha/futex.h

## Purpose
This header implements direct futex wait/wake syscalls for Linux Alpha targets.

## Important APIs/Data Structures
The inline API is `futex_wait`, `futex_wake`, and `cpu_relax`. The implementation uses explicit Alpha syscall register conventions and the global futex operation words `gomp_futex_wait` and `gomp_futex_wake`.

## Control Flow
Each futex helper loads syscall arguments into fixed registers, issues `callsys`, and retries without `FUTEX_PRIVATE_FLAG` if the kernel reports `ENOSYS`. `cpu_relax` is just a compiler barrier.

## Dependencies
It depends on Alpha syscall ABI details, `SYS_futex`, and libgomp's futex operation globals.

## Integration Points
This is one of the architecture-specific backends under the generic Linux wait/barrier/lock code, selected through `wait.h`.

## Risks
Architecture-specific inline syscall code is fragile: wrong clobber lists or register usage can break synchronization in nonobvious ways. The runtime also mutates global futex flags after `ENOSYS`, affecting subsequent waits process-wide.

## Test/Build Signals
Signals include successful Alpha builds and working barrier/lock wakeups on kernels with and without private-futex support.
