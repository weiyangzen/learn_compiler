# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_s390x.S

## Purpose
Provides the s390x version of the ThreadSanitizer setjmp-family interceptors. Like the RISC-V file, it preserves enough machine state to notify `__tsan_setjmp` before transferring to the real libc implementation.

## Important APIs/Data Structures
- Key APIs/symbols: `ASM_SYMBOL_INTERCEPTOR`.
- Key macros/constants: `CFA_OFFSET`, `R2_REL_OFFSET`, `R3_REL_OFFSET`, `R14_REL_OFFSET`, `R15_REL_OFFSET`, `FRAME_SIZE`.

## Control Flow
A single macro emits wrappers for `setjmp`, `_setjmp`, `sigsetjmp`, and `__sigsetjmp`. Each wrapper spills argument and return registers, adjusts the frame, calls `__tsan_setjmp`, restores the saved registers, and branches to the intercepted real entry point.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_asm.h"`.

## Integration Points
The file is tied to `sanitizer_asm.h`, the `interception` symbol table, and the C++ runtime longjmp handling in TSan. Its macro form keeps the wrapper logic uniform across all four exported entry points.

## Risks
Because this is hand-written assembly, wrong offsets or stale register-save assumptions immediately break unwinding and non-local control transfer tracking. The file also hardcodes frame-layout constants, so ABI or toolchain changes are a maintenance hotspot.

## Test/Build Signals
Successful assembly and link on s390x are the first signals. Runtime sanitizer tests that exercise longjmp recovery and stack restoration are the practical confirmation that the offsets and CFI metadata still match the platform ABI.
