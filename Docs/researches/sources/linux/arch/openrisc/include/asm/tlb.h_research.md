# Research: sources/linux/arch/openrisc/include/asm/tlb.h

## Purpose
Thin architecture wrapper that binds OpenRISC into the generic Linux TLB gather/shootdown interfaces.

## Important APIs/Data Structures
- macros/constants: `__ASM_OPENRISC_TLB_H__`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `linux/pagemap.h`, `asm-generic/tlb.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
