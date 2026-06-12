# Research: sources/linux/arch/parisc/include/asm/linkage.h

## Purpose
Assembly/C linkage macros for PARISC symbol declaration and calling-convention boundaries.

## Important APIs/Data Structures
Important macros/constants: `ASM_NL`, `ENTRY`, `ENTRY_CFI`, `ENDPROC_CFI`.

## Control Flow
Compile-time macro expansion only; low-level assembly and mixed-language files rely on the generated directives.

## Dependencies
Direct include dependencies: `asm/dwarf.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Widely included by entry code, assembly helpers, and any file that needs architecture-correct symbol annotations.

## Risks
Small macro changes have wide blast radius because symbol visibility and ABI entry points depend on them.

## Test/Build Signals
Signals are successful assembly/link across the architecture tree and correct exported symbol names in produced objects.
