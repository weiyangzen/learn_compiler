# Research: sources/gcc/libitm/config/loongarch/asm.h

## Purpose
Defines LoongArch assembler helper macros that abstract register width, floating-point width, and stack-pointer adjustment for the transactional assembly stubs. It is a portability header for `config/loongarch/sjlj.S`.

## Important APIs/Data Structures
Key macros are `GPR_L`, `GPR_S`, `SZ_GPR`, `ADDSP`, `FPR_L`, `FPR_S`, and `SZ_FPR`. The header also emits compile-time errors for unsupported GPR widths.

## Control Flow
All behavior is decided at preprocess time based on ABI macros such as `__loongarch_lp64`, `__loongarch_ilp32`, `__loongarch_double_float`, and `__loongarch_single_float`. The resulting macros are then expanded by assembly code when saving or restoring context.

## Dependencies
Depends on LoongArch ABI feature macros from the compiler. `config/loongarch/sjlj.S` is the primary consumer.

## Integration Points
This header bridges compiler-selected ABI variants to the LoongArch transactional begin/longjmp assembly. Its size macros must remain consistent with the C-side `gtm_jmpbuf` definition in `config/loongarch/target.h`.

## Risks
Unsupported or newly introduced ABI modes will fail at compile time because this header explicitly enumerates accepted cases. Macro drift relative to the C structure layout would break saved-context restoration.

## Test/Build Signals
Cross-building for LP64 vs ILP32 and with/without hardware floating point is the main build signal. Runtime abort tests on LoongArch validate that the save/restore macros match the actual jump-buffer layout.
