# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_riscv64.S

## Purpose
This RISC-V 64 assembly file implements TSan interceptors for `setjmp`, `_setjmp`, `sigsetjmp`, and `__sigsetjmp`. The wrappers save the architectural register state into the jump buffer while preserving TSan interception requirements.

## Important APIs/data structures
The exported interceptor symbols are produced through `ASM_SYMBOL_INTERCEPTOR(...)` and marked with `ASM_TYPE_FUNCTION`/`ASM_SIZE`. The data structure is the platform `jmp_buf` layout: the code stores `ra`, `sp`, saved registers `s0` through `s11`, and, for signal variants, records the signal-mask flag.

## Control flow
Each wrapper writes saved registers to fixed offsets from the buffer pointer in `a0`, sets return value `a0` to zero, and returns through `ret`. `sigsetjmp`/`__sigsetjmp` additionally store the save-mask argument before saving the remaining registers. There is no C callout in this file.

## Dependencies
It depends on `sanitizer_common/sanitizer_asm.h` for portable assembler symbol macros and on the RISC-V ELF calling convention and libc `jmp_buf` ABI used by compiler-rt.

## Integration points
The file is selected into the TSan runtime for riscv64 targets. It complements the generic setjmp interception layer so longjmp-based control flow does not bypass TSan's expected runtime wrappers.

## Risks
The highest risk is ABI drift: any mismatch in saved register offsets or signal-mask layout corrupts `jmp_buf`. Because this is hand-written assembly, ordinary C++ type checks do not protect it. It is architecture-specific and must not be generalized across platforms.

## Test/build signals
Successful riscv64 compiler-rt assembly builds are the first signal. Runtime setjmp/longjmp tests and TSan integration tests on riscv64 are needed to validate the layout. Build failures would usually appear as assembler macro or relocation errors.
