# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_loongarch64.S

## Purpose
This file implements LoongArch64 assembly interceptors for the setjmp family so TSan can record stack state before the real libc jump-buffer routine executes.

## Important APIs/data structures
- It defines wrappers for `setjmp`, `_setjmp`, `sigsetjmp`, and `__sigsetjmp`.
- All wrappers call hidden helper `__tsan_setjmp` with the original stack pointer.
- Real libc entry points are resolved through interception symbols like `_ZN14__interception11real_setjmpE`.
- CFI annotations describe the temporary frame layout for unwinding.

## Control flow
Each interceptor creates a small frame, saves frame/return registers plus the original `env` argument, computes the caller stack pointer via `$fp`, calls `__tsan_setjmp`, restores state, and performs a tail jump to the original libc symbol loaded from the interception pointer.

## Dependencies
The file depends on `sanitizer_asm.h` and the interception layer's real-function pointers. It assumes the LoongArch64 calling convention and register naming used by the assembler.

## Integration points
The captured stack information flows into TSan's `__tsan_setjmp` runtime logic, while the corresponding stack-pointer demangling for LoongArch `longjmp` lives in `tsan_platform_linux.cpp`.

## Risks
As with all assembly interceptors, the main risk is ABI drift: wrong frame sizing, argument preservation, or tail-jump resolution would break ordinary setjmp behavior or TSan's later longjmp stack restoration. Because this is a less common target, regressions may be harder to detect quickly.

## Test/build signals
There is no generic fallback in the file; successful assembly itself is the first signal. The use of LoongArch-specific registers and instructions makes target-specific build coverage necessary, and the platform longjmp XOR-key logic in the Linux layer is an indirect runtime signal that this path is expected to be exercised.
