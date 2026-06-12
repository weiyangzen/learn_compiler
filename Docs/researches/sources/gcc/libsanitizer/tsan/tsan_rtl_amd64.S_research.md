# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_amd64.S

## Purpose
This assembly file provides x86_64 setjmp-family interceptors for TSan. It captures the caller stack pointer through `__tsan_setjmp` before jumping to the real libc implementation.

## Important APIs/data structures
- Interceptors are emitted for `setjmp` or NetBSD `__setjmp14`, `_setjmp`, `sigsetjmp` or NetBSD `__sigsetjmp14`, and on eligible targets `__sigsetjmp`.
- The wrappers call hidden C++ helper `__tsan_setjmp`.
- GOT-resident interception symbols such as `_ZN14__interception11real_setjmpE` and peers point at the original libc entries.
- The file uses `_CET_ENDBR` and CFI directives so control-flow enforcement and unwinding metadata stay valid.

## Control flow
Each wrapper saves the incoming jump-buffer pointer, computes the original caller stack pointer based on platform-specific stack layout, calls `__tsan_setjmp`, restores arguments, and tail-jumps to the real libc function. `sigsetjmp` variants also preserve and restore the `savesigs` argument and temporary stack alignment.

## Dependencies
It depends on `sanitizer_asm.h` for portability macros and on the interception layer's real-function pointers. Platform-specific behavior is split across Linux, Apple, FreeBSD, and NetBSD preprocessor branches.

## Integration points
These wrappers feed stack-pointer capture into TSan's setjmp bookkeeping, and the platform recovery logic in `tsan_platform_linux.cpp` later reconstructs the saved stack pointer from `jmp_buf` contents when `longjmp` is intercepted.

## Risks
This code is tightly coupled to calling conventions and libc symbol naming. The stack-pointer offsets differ by OS, so any ABI drift can corrupt the captured stack pointer or break the original libc call. The multiple NetBSD-specific symbol forms are also easy places for build-time or link-time skew.

## Test/build signals
The file is enabled only on `__x86_64__`. The OS-specific conditional branches and the presence of CET annotations show that assembler, linker, and runtime validation must cover several distinct x86_64 environments rather than a single generic path.
