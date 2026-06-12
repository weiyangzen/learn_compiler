# Research: sources/gcc/libitm/config/linux/sparc/futex_bits.h

## Purpose
Provides the SPARC-specific raw futex syscall wrapper used by libitm on Linux. It handles both 32-bit and 64-bit SPARC trap conventions while translating kernel error returns into libitm’s expected negative-errno form.

## Important APIs/Data Structures
Defines `sys_futex0(std::atomic<int> *addr, int op, int val)` using registers `g1`, `o0`-`o3` and either trap `0x10` or `0x6d` depending on `__arch64__`. It also applies the standard Linux syscall error-range check against `-515`.

## Control Flow
The function loads syscall arguments, issues the trap, captures the return value from `o0`, and negates it when the kernel return falls into the error range. Successful results are returned unchanged.

## Dependencies
Depends on `<sys/syscall.h>`, SPARC inline assembly, and the common futex layer in `config/linux/futex.cc`. The large clobber list reflects the trap’s broad register impact.

## Integration Points
This is the architecture backend for futex waits and wakes on SPARC Linux, and thus an indirect dependency of the Linux `gtm_rwlock`.

## Risks
Trap-number and error-range handling are architecture-specific and easy to get subtly wrong. Because the wrapper is only exercised under contention, failures may evade simple smoke tests.

## Test/Build Signals
Assembly compilation on 32-bit and 64-bit SPARC is the build signal. Runtime contention tests through the Linux lock path are the meaningful behavioral check.
