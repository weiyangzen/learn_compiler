# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_1_regs.h

## Purpose
This auto-generated header defines the MMIO offsets for Goya DMA channel 1. It mirrors the DMA channel 0 layout but at a different base address, indicating a replicated hardware engine instance.

## Important APIs/Data Structures
- Channel 1 exposes the same register families as channel 0: `CFG0/CFG1`, error/completion addresses, linear DMA source/destination/size, `COMIT_TRANSFER`, `STS0..4`, rate-limit controls, `CFG2`, tensor DMA source and destination geometry registers, and `MEM_INIT_BUSY`.
- The base offset range starts at `0x409000`, distinguishing this channel from channel 0 while preserving identical internal ordering.

## Control Flow
The control flow is the same as for channel 0: configure attributes, program addresses and sizes, launch via `COMIT_TRANSFER`, and monitor status. The duplicated layout strongly suggests common driver code can parameterize by channel base and reuse one programming sequence across DMA instances.

## Dependencies
This header provides only offsets. In practice it depends on a shared field-definition source for the `DMA_CH` prototype; within the listed files, `dma_ch_0_masks.h` is the closest semantic companion because the channel register layout is structurally identical.

## Integration Points
- Multi-channel DMA scheduling that chooses channel 1 as a worker.
- Shared DMA helper code that abstracts over channel index and base address.
- Fault analysis paths that dump per-channel state.

## Risks
- Because the layout is replicated, copy-paste driver code can accidentally use channel 0 masks or base assumptions in the wrong context.
- Lack of a channel-1-specific mask header in the provided set means consumers must rely on prototype-level knowledge rather than name-matched helpers.
- Parallel channel use raises synchronization and resource-allocation concerns outside the scope of this file.

## Test/Build Signals
Good signals are successful reuse of generic DMA helpers against channel 1, correct per-channel register dumps, and runtime transfers that behave identically to channel 0 aside from independent channel selection.
