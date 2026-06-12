# Research: sources/linux/arch/arm/include/asm/mach/dma.h

## Purpose
This header file describes the interface between the generic DMA handler (dma.c) and the architecture-specific DMA backends (dma-*.c)

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `isa_dma_add`.
- Important data structures include structs `dma_struct`, `dma_ops`.
- Extern symbols referenced or declared here include `isa_dma_add`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `isa_dma_add` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `dma_struct`, `dma_ops`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration is platform-facing: machine descriptors, board support code, and early boot setup consume this interface to attach platform-specific behavior to generic ARM paths.
- Key integration hooks visible in this file are `isa_dma_add`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- This file does not expose a conventional self-named include guard, so safe inclusion depends more on include discipline and the surrounding build context.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
