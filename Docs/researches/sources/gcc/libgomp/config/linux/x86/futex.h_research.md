# Research: sources/gcc/libgomp/config/linux/x86/futex.h

## Purpose
Implements x86/x86_64 futex syscalls and pause-based spin relaxation for Linux libgomp.

## Important APIs/Data Structures
- `__futex_wait` and `__futex_wake` issue raw syscalls via `syscall` on x86_64 or `int $0x80` on 32-bit x86.
- `futex_wait` and `futex_wake` manage one-time `ENOSYS` fallback from private to shared futexes.
- `cpu_relax` uses `__builtin_ia32_pause()`.

## Control Flow
- The syscall ABI branches on `__x86_64__`.
- Wait/wake wrappers mutate shared opcode globals if the kernel rejects private futexes, then retry once.

## Dependencies
- Uses Linux futex globals from `mutex.c`.
- Consumed through `wait.h`.

## Integration Points
- Backbone for x86 Linux mutexes, semaphores, and pointer locks in this subset.
- `cpu_relax` gives the spin loops in `wait.h` a hardware-friendly pause instruction.

## Risks
- Inline assembly must preserve calling convention and clobbers precisely.
- The global private-futex downgrade is process-wide and unsynchronized, though benign by design.

## Test/Build Signals
- x86 and x86_64 builds validate both syscall paths.
- Lock contention benchmarks are a useful runtime signal for the `pause`-based spin path.
