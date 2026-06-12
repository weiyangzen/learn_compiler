# Research: sources/linux/arch/arm/include/asm/dma.h

## Purpose
This is the maximum virtual address which can be DMA'd from.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `claim_dma_lock`, `request_dma`, `free_dma`, `enable_dma`, `disable_dma`, `dma_channel_active`, `set_dma_sg`, `__set_dma_addr`, and 4 more.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_DMA_H`, `MAX_DMA_ADDRESS`, `ARCH_LOW_ADDRESS_LIMIT`, `DMA_MODE_MASK`, `DMA_MODE_READ`, `DMA_MODE_WRITE`, `DMA_MODE_CASCADE`, `DMA_AUTOINIT`, and 3 more.
- Extern symbols referenced or declared here include `arm_dma_zone_size`, `arm_dma_limit`, `dma_spin_lock`, `set_dma_page`, `request_dma`, `free_dma`, and 9 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_ZONE_DMA`, `CONFIG_ISA_DMA_API`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `claim_dma_lock`, `request_dma`, `free_dma`, `enable_dma`, and 8 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/spinlock.h`, `linux/scatterlist.h`, `mach/isa-dma.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_ZONE_DMA`, `CONFIG_ISA_DMA_API`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `arm_dma_zone_size`, `arm_dma_limit`, `dma_spin_lock`, `set_dma_page`, `request_dma`, `free_dma`, `enable_dma`, `disable_dma`, and 8 more; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- Header guard `__ASM_ARM_DMA_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 2 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
