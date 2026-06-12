# Research: sources/linux/arch/openrisc/include/asm/spr_defs.h

## Purpose
Master list of OpenRISC SPR group numbers, register offsets, and bitfields. It is the numeric hardware contract underlying MMU, cache, timer, debug, and interrupt code.

## Important APIs/Data Structures
- macros/constants: `SPR_DEFS__H`, `MAX_GRPS`, `MAX_SPRS_PER_GRP_BITS`, `MAX_SPRS_PER_GRP`, `MAX_SPRS`, `SPRGROUP_SYS`, `SPRGROUP_DMMU`, `SPRGROUP_IMMU`, `SPRGROUP_DC`, `SPRGROUP_IC`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Dependencies are primarily the architecture headers and generic kernel declarations that include this contract.

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Numeric hardware definitions become de facto ABI for the architecture subtree; a wrong bit or offset misprograms hardware with few compile-time clues.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
