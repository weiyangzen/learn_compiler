# Research: sources/linux/arch/loongarch/include/asm/unwind_hints.h

## Purpose
Defines lightweight assembly annotations that describe special unwind boundaries in handwritten LoongArch entry code.

## Important APIs/Data Structures
Notable macros/constants: `UNWIND_HINT_SAVE`, `UNWIND_HINT_RESTORE`. Assembly labels/macros: `UNWIND_HINT_UNDEFINED`, `UNWIND_HINT_END_OF_STACK`, `UNWIND_HINT_REGS`, `UNWIND_HINT_FUNC`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `UNWIND_HINT_UNDEFINED`, `UNWIND_HINT_END_OF_STACK`, `UNWIND_HINT_REGS`, `UNWIND_HINT_FUNC`.

## Dependencies
Direct dependencies visible in this file include `linux/objtool.h`, `asm/orc_types.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
