# Research: sources/linux/arch/parisc/include/asm/jump_label.h

## Purpose
PARISC jump-label support for static keys.

## Important APIs/Data Structures
Defined inline/local routines: `arch_static_branch`, `arch_static_branch_jump`. Important macros/constants: `JUMP_LABEL_NOP_SIZE`.

## Control Flow
Provides the architecture patching metadata and helpers that let generic static-key code replace branch instructions at runtime.

## Dependencies
Direct include dependencies: `linux/types.h`, `linux/stringify.h`, `asm/assembly.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Used by the generic jump-label subsystem and depends on alternative/patching support.

## Risks
If instruction encoding or patch-site metadata is wrong, static keys can redirect control flow incorrectly in hot paths.

## Test/Build Signals
Signals are successful static-key patching during boot and correct enable/disable behavior for features built on jump labels.
