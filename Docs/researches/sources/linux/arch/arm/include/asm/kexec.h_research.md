# Research: sources/linux/arch/arm/include/asm/kexec.h

## Purpose
Maximum physical address we can use pages from

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `crash_setup_regs`.
- Important data structures include structs `kimage_arch`.
- Notable macros or constants include `_ARM_KEXEC_H`, `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, `KEXEC_ARM_ATAGS_OFFSET`, `KEXEC_ARM_ZIMAGE_OFFSET`, and 5 more.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `crash_setup_regs` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `kimage_arch`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `crash_setup_regs`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- Header guard `_ARM_KEXEC_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
