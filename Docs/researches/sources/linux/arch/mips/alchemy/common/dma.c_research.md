# Research: sources/linux/arch/mips/alchemy/common/dma.c

## Purpose
This file implements the older simple DMA channel allocator for Au1000-class SoCs. It provides a small API for binding a logical DMA-capable device to one of the fixed hardware channels and optionally attaching an IRQ handler.

## Important APIs/Data Structures
The central data structure is the exported `au1000_dma_table[NUM_AU1000_DMA_CHANNELS]`.
The public APIs are `request_au1000_dma()` and `free_au1000_dma()`.
Internally, the static device tables map abstract DMA device IDs to FIFO physical addresses and default DMA mode bits.

## Control Flow
At boot, `au1000_dma_init()` chooses the IRQ base corresponding to the detected CPU type and fills each DMA channel entry with its IRQ number. During runtime, `request_au1000_dma()` validates the device ID, finds a free channel, optionally requests its IRQ, programs the channel metadata, and calls `init_dma()` before returning the channel number. `free_au1000_dma()` disables the channel, frees the IRQ if one was attached, and marks the slot free again.

## Dependencies
It depends on low-level DMA helper macros and types from `au1000_dma.h`, on CPU type detection, and on the generic IRQ subsystem.

## Integration Points
Legacy Alchemy peripheral drivers call this allocator rather than using the descriptor-based DMA path. The exported `au1000_dma_table` also exposes channel state to other kernel code and to the `au1000_dma_read_proc()` status helper.

## Risks
There is no locking around free-channel discovery or state mutation, so callers rely on the historical assumption that DMA allocation happens in a disciplined board/driver sequence. The AU1100 special-case second-bank device table is another maintenance edge because it changes the valid device-ID range.

## Test/Build Signals
The `arch_initcall` prints `Alchemy DMA initialized` on supported CPUs. Drivers that request channels should receive stable IRQ assignments derived from the detected SoC's DMA interrupt base.
