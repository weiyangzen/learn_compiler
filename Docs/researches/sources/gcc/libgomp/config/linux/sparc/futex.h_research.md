# Research: sources/gcc/libgomp/config/linux/sparc/futex.h

## Purpose
Provides SPARC-specific futex syscall wrappers for Linux libgomp synchronization.

## Important APIs/Data Structures
- `sys_futex0` uses trap-based syscalls with register variables for `g1` and `o0-o3`.
- `futex_wait` and `futex_wake` support `ENOSYS` fallback by dropping `FUTEX_PRIVATE_FLAG`.
- `cpu_relax` reads `%ccr` into `%g0` as a low-cost serialization hint.

## Control Flow
- The syscall path differs for 32-bit and 64-bit SPARC through `SYSCALL_STRING`.
- The wrapper returns the syscall result in `o0`; higher-level wait/wake functions downgrade once on unsupported private futex operations.

## Dependencies
- Includes `<sys/syscall.h>`.
- Shares `gomp_futex_wait`/`gomp_futex_wake` globals with the rest of Linux synchronization.

## Integration Points
- Selected by `linux/wait.h` for SPARC builds and therefore underpins all futex-based Linux primitives in this subset.

## Risks
- Trap ABI differences between SPARC variants make this code especially target-specific.
- A wrong clobber list or condition-code assumption would fail only at runtime under contention.

## Test/Build Signals
- Cross-target compilation for SPARC32/SPARC64 is the build signal.
- Barrier/mutex contention tests are the runtime signal.
