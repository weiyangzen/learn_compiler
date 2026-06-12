# Research: sources/linux/include/linux/dma/sprd-dma.h

## Purpose
This header defines Spreadtrum DMA channel, trigger, request, interrupt, and link-list descriptor metadata for DMA engine clients.

## Important APIs/Data Structures
`SPRD_DMA_FLAGS()` packs channel mode, trigger mode, request mode, and interrupt type into a flags word. Enums define normal/link-list/software-list channel modes, transfer trigger modes, request modes, interrupt types, and many configuration constants. `struct sprd_dma_linklist` describes a hardware link-list descriptor with source, destination, fragment length, block length, transaction length, step values, wrap pointers, and linked-list pointer.

## Control Flow
Clients or the controller driver pack mode flags and build link-list descriptors for the desired transfer pattern. The DMA engine consumes descriptors and raises interrupts according to the selected interrupt type.

## Dependencies
It depends on the Spreadtrum DMA controller implementation, DMA engine transaction setup, and hardware descriptor layout.

## Integration Points
The header is the shared descriptor and flag contract between Spreadtrum peripheral drivers and the DMA controller.

## Risks
Packed flags must use the correct shifts and enum values. Descriptor fields are hardware ABI; length, step, and wrap mistakes can cause memory corruption.

## Test/Build Signals
Signals include Spreadtrum DMA builds, normal and linked-list transfers, request/trigger mode coverage, interrupt mode behavior, and descriptor boundary validation.
