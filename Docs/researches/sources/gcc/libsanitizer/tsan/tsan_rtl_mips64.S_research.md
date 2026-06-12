# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_mips64.S

## Purpose
This assembly file implements MIPS64 setjmp-family interceptors for TSan, capturing stack information before deferring to the original libc routines.

## Important APIs/data structures
- It defines wrappers for `setjmp`, `_setjmp`, `sigsetjmp`, and `__sigsetjmp`.
- Each wrapper calls `__tsan_setjmp`.
- Interception symbols such as `_ZN14__interception11real_setjmpE` hold the real libc function addresses.
- The wrappers explicitly save and restore `$gp`, `$fp`, `$ra`, and preserved temporary state because MIPS PIC/GOT handling is part of the ABI contract.

## Control flow
Each interceptor allocates a frame, saves required registers and arguments, rebuilds the GOT pointer for PIC execution, computes the caller stack pointer, calls `__tsan_setjmp`, restores arguments and ABI state, then loads the real libc target into `$t9` and jumps there. `sigsetjmp` variants preserve both `env` and `savesig`.

## Dependencies
This file depends on the assembler environment understanding MIPS64 PIC relocation forms and on the interception layer providing the real libc function pointers.

## Integration points
The wrappers feed `__tsan_setjmp` in the C++ runtime. Unlike some other architectures, `tsan_platform_linux.cpp` currently treats MIPS64 longjmp stack pointers as unmangled, so the assembly side mainly provides capture rather than decode complexity.

## Risks
MIPS PIC and GOT handling are easy failure points. If `$gp` reconstruction or `$t9` tail-call setup is wrong, the wrapper can jump to the wrong function or break return/linkage state. Because the runtime assumes setjmp semantics remain identical, even small ABI mistakes are high impact.

## Test/build signals
The use of raw `.set noreorder`, PIC relocations, and register save/restore sequences is a strong target-specific build signal. Runtime coverage also depends on intercepting real setjmp-family calls on MIPS64, since static compilation success alone does not validate the ABI-sensitive path.
