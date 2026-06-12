# Research: sources/linux/arch/mips/loongson2ef/lemote-2f/dma.c

## Purpose
- Defines Lemote 2F DMA address translation, including a special case for addresses above the standard southbridge window.

## Important APIs/Data Structures
- `phys_to_dma()` maps physical addresses by ORing `0x80000000`.
- `dma_to_phys()` returns addresses above `0x8fffffff` unchanged and otherwise strips the aperture bits with `0x0fffffff`.

## Control Flow
- The reverse translation contains the only branch, preserving already high DMA addresses instead of folding them back.

## Dependencies
- Implements the direct-DMA hooks expected by the architecture DMA layer and assumes the Lemote 2F aperture layout.

## Integration Points
- Used by device drivers through the generic DMA API and must match the PCI and southbridge mapping programmed elsewhere.

## Risks
- The asymmetry in `dma_to_phys()` reflects board quirks; a wrong threshold would mis-handle some DMA buffers.

## Test/Build Signals
- Functional DMA on storage, networking, and USB devices is the practical validation.
