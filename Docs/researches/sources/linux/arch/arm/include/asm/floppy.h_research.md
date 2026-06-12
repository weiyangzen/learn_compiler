# Research: sources/linux/arch/arm/include/asm/floppy.h

## Purpose
Note that we don't touch FLOPPY_DMA nor FLOPPY_IRQ here

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `fd_dma_setup`, `driveswap`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_FLOPPY_H`, `fd_outb`, `fd_inb`, `fd_request_irq`, `fd_free_irq`, `fd_disable_irq`, `fd_enable_irq`, `fd_dma_setup`, and 10 more.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `fd_dma_setup`, `driveswap` mostly compute simple values inline or forward work to out-of-line implementations.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `fd_dma_setup`, `driveswap`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_FLOPPY_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
