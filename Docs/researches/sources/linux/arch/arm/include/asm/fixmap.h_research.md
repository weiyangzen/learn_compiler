# Research: sources/linux/arch/arm/include/asm/fixmap.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for fixmap.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `__set_fixmap`, `early_fixmap_init`.
- Important data structures include enums `fixed_addresses`.
- Notable macros or constants include `_ASM_FIXMAP_H`, `FIXADDR_START`, `FIXADDR_END`, `FIXADDR_TOP`, `NR_FIX_BTMAPS`, `FIX_BTMAPS_SLOTS`, `TOTAL_FIX_BTMAPS`, `FIXMAP_PAGE_COMMON`, and 5 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_MMU`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `__set_fixmap`, `early_fixmap_init` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/pgtable.h`, `asm/kmap_size.h`, `asm-generic/fixmap.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_MMU`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `__set_fixmap`, `early_fixmap_init`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- Header guard `_ASM_FIXMAP_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
