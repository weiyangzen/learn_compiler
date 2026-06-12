# Research: sources/linux/arch/s390/include/asm/fpu-insn-asm.h

## Purpose
Provides assembler-only macro definitions for s390 floating-point and vector instruction encodings when toolchains do not expose convenient mnemonics directly. It is the low-level companion to `asm/fpu-insn.h`.

## Important APIs/data structures
Defines register-decoding and encoding macros such as `GR_NUM`, `VX_NUM`, and `RXB`, plus a large catalog of instruction-format macros that emit `.insn`, `.byte`, or `.word` sequences for vector operations.

## Control flow
There is no runtime C control flow here. The file is consumed by the assembler, where macros first normalize register operands, then derive RXB/high-bit state, then emit the final instruction bytes for the selected vector instruction form.

## Dependencies
It refuses direct inclusion and requires `__ASM_S390_FPU_INSN_H` to be set by `asm/fpu-insn.h`. Most content is behind `__ASSEMBLER__`, so it only participates in assembly or inline-assembly include flows.

## Integration points
Used by `asm/fpu-insn.h` via `.include "asm/fpu-insn-asm.h"` so C inline helpers can reference stable mnemonic-like spellings even on older/binutils-limited environments. Any in-kernel FPU/vector user indirectly depends on these encodings being correct.

## Risks
Encoding bugs here are architecture-critical: a wrong RXB bit, register decode, or format macro silently generates the wrong instruction stream. Because the file is macro-heavy and repetitive, maintenance mistakes are easy and review must focus on bit placement and operand ordering.

## Test/build signals
The strongest signals are successful s390 assembly, objdump inspection of generated instructions, and runtime survival of vector/FPU call sites that use `asm/fpu-insn.h`. There is no standalone test hook in this header.
