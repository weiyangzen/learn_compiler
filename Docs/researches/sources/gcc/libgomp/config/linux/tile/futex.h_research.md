# Research: sources/gcc/libgomp/config/linux/tile/futex.h

## Purpose
Implements Tile-specific futex syscall access and memory-barrier helpers for Linux libgomp.

## Important APIs/Data Structures
- `sys_futex0` issues `swint1` using Tile register constraints.
- `futex_wait` and `futex_wake` directly use kernel `FUTEX_WAIT`/`FUTEX_WAKE`.
- `cpu_relax` is a compiler barrier.
- `atomic_write_barrier` maps to `__sync_synchronize`.

## Control Flow
- The raw syscall helper writes arguments into designated registers and ignores the returned error code.
- `futex_wait` and `futex_wake` are simple wrappers with no `ENOSYS` downgrade logic because Linux futex constants are used directly.

## Dependencies
- Includes `<sys/syscall.h>` and `<linux/futex.h>`.

## Integration Points
- Used via `linux/wait.h` on Tile targets.
- `atomic_write_barrier` is an extra helper that may be consumed by included generic synchronization code expecting a write barrier.

## Risks
- Unlike other Linux futex shims, there is no explicit handling of private-futex fallback; that assumption is target-specific.
- The helper discards syscall status, so errors are intentionally ignored.

## Test/Build Signals
- Build success confirms inline assembly syntax and kernel constant availability.
- Runtime hangs under contention would be the main indicator of syscall misuse.
