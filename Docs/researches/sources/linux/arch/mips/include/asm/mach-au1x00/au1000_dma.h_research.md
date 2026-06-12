# Research: sources/linux/arch/mips/include/asm/mach-au1x00/au1000_dma.h

## Purpose
This header defines the classic Au1000 DMA engine programming model. It covers channel register offsets, mode bits, device IDs, the `dma_chan` descriptor used by the arch code, and a substantial inline helper layer for claiming channels, programming buffers, starting/stopping transfers, and reading residue/status.

## Important APIs/Data Structures
The main data structure is `struct dma_chan`. Important APIs are `request_au1000_dma()`, `free_au1000_dma()`, `get_dma_chan()`, `claim_dma_lock()/release_dma_lock()`, `init_dma()`, `set_dma_mode()`, `set_dma_fifo_addr()`, `set_dma_addr*()`, `set_dma_count*()`, `start_dma()`, `halt_dma()`, `disable_dma()`, `get_dma_residue()`, and related helpers for done bits and active buffers.

## Control Flow
A driver first allocates a DMA channel by device ID, then initializes it via `init_dma()`, programs transfer mode and FIFO/buffer addresses, enables buffers, and starts the transfer. Completion is tracked via IRQs and done bits; teardown uses `halt_dma()` and `free_au1000_dma()`. Locking around shared tables and hardware setup is provided by the exported spinlock helpers.

## Dependencies
This header includes `linux/io.h`, `linux/spinlock.h`, and `linux/delay.h`, and it relies on raw MMIO access plus `CPHYSADDR()`. It also depends on external definitions in `arch/mips/au1000/common/dma.c` for the channel table, lock, and allocation functions.

## Integration Points
It integrates with low-level peripheral drivers that use the fixed Au1000 DMA engine, especially UART, AC97, I2S, SD, and USB-device endpoints as encoded by the device IDs. The header is a bridge between generic driver logic and the Alchemy-specific DMA controller state machine.

## Risks
The helpers are permissive and often fail silently by returning on invalid channels, which can hide setup bugs. Poll-based halt behavior can also time out, and incorrect mode programming can skew endianness, data width, or buffer ownership in ways that only show up under active transfers.

## Test/Build Signals
Compile-time signals include correct visibility of `irq_handler_t`, MMIO helpers, and `CPHYSADDR()`. Runtime validation is successful DMA allocation, interrupt delivery, expected buffer completion bits, and accurate residue reporting across 8/16/32-bit transfer widths.
