# Research: sources/linux/arch/arm/include/asm/memblock.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for memblock.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `arm_memblock_init`, `arm_memblock_steal`.
- Important data structures include structs `machine_desc`.
- Notable macros or constants include `_ASM_ARM_MEMBLOCK_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `arm_memblock_init`, `arm_memblock_steal` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `machine_desc`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `arm_memblock_init`, `arm_memblock_steal`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- Header guard `_ASM_ARM_MEMBLOCK_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
