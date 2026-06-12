# Research: sources/linux/arch/arm/include/asm/outercache.h

## Purpose
Declares the outer-cache callback table and inline wrappers used to control ARM external L2 cache implementations.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `outer_inv_range`, `outer_resume`.
- Important data structures include structs `l2x0_regs`, `outer_cache_fns`.
- Notable macros or constants include `__ASM_OUTERCACHE_H`.
- Extern symbols referenced or declared here include `outer_cache`, `outer_disable`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_OUTER_CACHE_SYNC`, `CONFIG_OUTER_CACHE`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `outer_inv_range`, `outer_resume` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/types.h`.
- Struct-level dependencies visible here include `l2x0_regs`, `outer_cache_fns`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_OUTER_CACHE_SYNC`, `CONFIG_OUTER_CACHE`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `outer_cache`, `outer_disable`, `outer_inv_range`, `outer_resume`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- Header guard `__ASM_OUTERCACHE_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 2 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
