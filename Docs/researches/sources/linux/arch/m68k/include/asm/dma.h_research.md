# Research: sources/linux/arch/m68k/include/asm/dma.h

## Purpose
This header supplies the minimal DMA-address boundary definition needed by generic memory-allocation code on m68k.

## Important APIs/Data Structures
The only exported interface is `MAX_DMA_ADDRESS`, defined as `PAGE_OFFSET`.

## Control Flow
There is no control flow. The constant is used by allocation logic at compile time and runtime.

## Dependencies
It assumes `PAGE_OFFSET` is defined by the architecture memory model.

## Integration Points
It integrates with the bootmem allocator and generic code that still expects `MAX_DMA_ADDRESS` to exist.

## Risks
The comment makes clear this is mostly a compatibility definition rather than a rich DMA model. If consumers infer more precise DMA capabilities from it, they may make poor assumptions.

## Test/Build Signals
The main signal is successful compilation of generic allocators and DMA-aware code that references `MAX_DMA_ADDRESS`.
