# Research: sources/linux/arch/parisc/include/asm/dwarf.h

## Purpose
Provides PARISC-specific DWARF register numbering and unwind constants used by debugging and unwinder code.

## Important APIs/Data Structures
Important macros/constants: `CFI_STARTPROC`, `CFI_ENDPROC`, `CFI_DEF_CFA`, `CFI_REGISTER`, `CFI_REL_OFFSET`, `CFI_UNDEFINED`.

## Control Flow
Static constant definitions only; unwind/debug code reads these mappings when emitting or interpreting frame metadata.

## Dependencies
Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Used by stack unwinding, debug info consumers, and low-level tooling that needs architectural register IDs.

## Risks
Incorrect register numbering breaks unwind accuracy and makes crash analysis misleading.

## Test/Build Signals
Signals are successful build of unwind/debug code and correct register naming in stack traces or debugger integrations.
