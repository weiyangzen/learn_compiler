# Research: sources/linux/arch/arm/mach-rpc/include/mach/isa-dma.h

## Purpose
Defines the RPC machine’s ISA-DMA channel numbering and boundary constraints.

## Important APIs/Data Structures
- Enumerates hardware channels `DMA_0`-`DMA_S1` plus virtual channels for floppy and sound.
- Aliases `DMA_FLOPPY` to the virtual floppy channel.
- `IOMD_DMA_BOUNDARY` constrains DMA segments to `PAGE_SIZE - 1`.

## Control Flow
No runtime flow. The DMA backend and ISA DMA clients use these identifiers to agree on channel indices and transfer limits.

## Dependencies
Depends on `PAGE_SIZE` from broader architecture headers.

## Integration Points
Used directly by `dma.c` and any RPC driver requesting ISA DMA channels.

## Risks
Channel-ID or boundary mismatches can send drivers to the wrong backend or create impossible transfer requests.

## Test/Build Signals
Indirect validation comes from correct DMA channel registration and client operation.
