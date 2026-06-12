# Research: sources/linux/arch/arm/kernel/dma.c

## Purpose
Implements the common ARM front-end for legacy DMA channel management, delegating hardware-specific work to per-channel `dma_t` operation tables.

## Important APIs/Data Structures
Exports `isa_dma_add`, `request_dma`, `free_dma`, `set_dma_sg`, `__set_dma_addr`, `set_dma_count`, `set_dma_mode`, `enable_dma`, `disable_dma`, `dma_channel_active`, `set_dma_page`, `set_dma_speed`, and `get_dma_residue`. Maintains `dma_chan[MAX_DMA_CHANNELS]`, exported `dma_spin_lock`, and per-channel `dma_t`/`d_ops`.

## Control Flow
Channels are registered with `isa_dma_add()`. Clients then acquire ownership with `request_dma()`, configure buffer/mode state in the `dma_t`, and start or stop transfer through delegated `d_ops->enable/disable`. Procfs support in `proc_dma_init()` exposes registered channels and owners. Error paths mostly log misuse such as freeing active channels or enabling unallocated ones.

## Dependencies
Depends on `asm/dma.h`, machine DMA operations from `asm/mach/dma.h`, scatterlist helpers, and procfs/seq_file infrastructure.

## Integration Points
Acts as the architecture shim between generic drivers using legacy DMA APIs and board/SoC-specific DMA engine backends. The exported raw spinlock also coordinates lower-level DMA register access.

## Risks
This code assumes callers obey the old DMA ownership protocol. Several misuse cases call `BUG()` or only log errors, so incorrect driver sequencing can crash or corrupt transfers.

## Test/Build Signals
Working channel allocation, residue reporting, and `/proc/dma` contents are runtime signals. Many failure modes emit explicit `pr_err()` diagnostics.
