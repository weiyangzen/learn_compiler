# Research: sources/gcc/libitm/config/linux/powerpc/futex_bits.h

## Purpose
Implements the PowerPC-specific raw futex syscall wrapper used by libitm’s Linux synchronization code. It bypasses libc and encodes the PowerPC syscall convention directly in inline assembly.

## Important APIs/Data Structures
Defines `sys_futex0(std::atomic<int> *addr, int op, int val)` with register-bound arguments `r0`, `r3`-`r6`. The wrapper inspects condition bits after `sc; mfcr` to determine whether the kernel reported an error.

## Control Flow
The function loads the futex arguments, performs the `sc` system call, captures the condition register, and returns either `r3` for errors or `0` for success in the paths shown here. The implementation deliberately follows PowerPC syscall register conventions instead of using libc `syscall()`.

## Dependencies
Depends on `<sys/syscall.h>`, PowerPC inline assembly, and the futex caller protocol in `config/linux/futex.cc`. It also assumes the clobber set used by glibc’s sysdep conventions is sufficient.

## Integration Points
This file binds PowerPC Linux to libitm’s common futex abstraction. The futex-based Linux reader-writer lock reaches this code whenever it blocks or wakes threads on PowerPC.

## Risks
Architecture syscall wrappers are sensitive to ABI and error-bit interpretation, so mistakes surface as lock failures under contention. The wrapper’s return handling is specialized enough that regressions may only appear on actual PowerPC hardware or emulation.

## Test/Build Signals
Assembly compilation is the basic build signal. Contended locking tests on PowerPC Linux are the main runtime verification for correctness and wake-up behavior.
