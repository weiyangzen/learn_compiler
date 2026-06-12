# Research: sources/linux/arch/x86/include/asm/asm.h

## Purpose
Provides shared x86 assembler-side helper macros for operand sizing, register naming, annotations, and section emission conventions used by hand-written assembly.

## Important APIs/Data Structures
Notable macros/constants: `_ASM_X86_ASM_H`, `_ASM_BYTES`, `__ASM_SIZE`, `__ASM_REG`, `_ASM_PTR`, `_ASM_ALIGN`, `_ASM_MOV`, `_ASM_INC`, `_ASM_DEC`, `_ASM_ADD`, `_ASM_SUB`, `_ASM_XADD`.

## Control Flow
Control is entirely macro expansion. Assembly files include this header so the preprocessor can normalize 32-bit versus 64-bit spellings and emit consistent metadata.

## Dependencies
Direct dependencies are `linux/annotate.h`, `linux/stringify.h`, `asm/asm-offsets.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to x86 architecture support.

## Risks
A bad macro here propagates broadly across assembly sources and can change instruction width, register selection, or annotation layout in hard-to-debug ways.

## Test/Build Signals
Relevant signals are compile-time coupling to 3 include(s), 72 macro/constant definition(s), header size of about 258 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
