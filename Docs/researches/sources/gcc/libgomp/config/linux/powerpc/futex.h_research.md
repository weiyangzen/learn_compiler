# Research: sources/gcc/libgomp/config/linux/powerpc/futex.h

## Purpose
Implements PowerPC-specific futex syscalls and CPU relax behavior for Linux synchronization primitives.

## Important APIs/Data Structures
- `sys_futex0(int *addr, int op, int val)` issues the raw `SYS_futex` system call via `sc`.
- `futex_wait` and `futex_wake` wrap syscall invocation and handle `ENOSYS` fallback.
- `cpu_relax` is a compiler barrier only.

## Control Flow
- `sys_futex0` loads PowerPC argument registers, performs `sc`, inspects the condition bit from `mfcr`, and returns an error code or zero.
- `futex_wait`/`futex_wake` retry once after clearing `FUTEX_PRIVATE_FLAG` if the kernel rejects private futexes.

## Dependencies
- Includes `<sys/syscall.h>`.
- Uses `gomp_futex_wait` and `gomp_futex_wake` globals from Linux `mutex.c`.

## Integration Points
- Included through `linux/wait.h` by mutex, semaphore, ptrlock, and barrier code on PowerPC Linux.

## Risks
- Inline assembly register/clobber definitions are architecture-sensitive.
- `cpu_relax` provides no hardware pause hint, so hot spinning may be less efficient than on x86.

## Test/Build Signals
- Successful compilation validates syscall ABI assumptions for the configured PowerPC target.
- Runtime contention tests would expose syscall argument or wakeup bugs quickly as deadlocks.
