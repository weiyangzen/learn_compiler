# Research: sources/linux/arch/openrisc/include/asm/text-patching.h

## Purpose
Declares the architecture API for safely rewriting OpenRISC instructions in kernel text at runtime.

## Important APIs/Data Structures
- declarations: `patch_insn_write`
- macros/constants: `_ASM_OPENRISC_PATCHING_H`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `linux/types.h`

## Integration Points
- Exposes declarations such as `patch_insn_write` to other OpenRISC translation units.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
