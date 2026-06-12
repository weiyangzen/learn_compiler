# Research: sources/linux/arch/mips/alchemy/common/dbdma.c

## Purpose
This file implements the descriptor-based DMA manager used on later Alchemy parts such as Au1550, Au1200, and Au1300. It owns the hardware channel allocator, per-SoC DMA device tables, descriptor-ring management, interrupt dispatch, and suspend/resume state preservation.

## Important APIs/Data Structures
Core data structures are the per-SoC `dbdev_tab_t` tables, `chan_tab_t`, `au1x_ddma_desc_t`, and `dbdma_global_t`.
Important exported APIs include `au1xxx_dbdma_chan_alloc()`, `au1xxx_dbdma_ring_alloc()`, `au1xxx_dbdma_put_source()`, `au1xxx_dbdma_put_dest()`, `au1xxx_dbdma_get_dest()`, `au1xxx_dbdma_start()`, `au1xxx_dbdma_stop()`, `au1xxx_dbdma_reset()`, `au1xxx_dbdma_chan_free()`, and `au1xxx_ddma_add_device()/del_device()`.

## Control Flow
Initialization happens in `alchemy_dbdma_init()`, which selects a device table and interrupt based on CPU type, then calls `dbdma_setup()` to allocate the working device table, reset global controller state, request the DBDMA interrupt, and register syscore PM hooks. Runtime users allocate a source/destination pairing, allocate a descriptor ring, queue buffers or whole descriptors, start the engine, and receive completion callbacks from `dbdma_interrupt()`, which advances the current descriptor pointer after acknowledging the channel interrupt.

## Dependencies
It depends on Alchemy DMA register definitions, non-coherent DMA behavior (`dma_default_coherent` and cache maintenance helpers), the interrupt subsystem, and syscore PM registration.

## Integration Points
Peripheral drivers use the exported APIs directly. The PM callbacks preserve controller state across system suspend. Device IDs in the static tables are the contract between this manager and on-chip consumers such as PSC, SD, USB, MAC, NAND, and AES blocks.

## Risks
The API encodes channel handles as pointer-valued `u32`, which assumes the 32-bit MIPS environment this code targets. Locking is intentionally minimal and would be fragile under misuse by multiple producers. Alignment and cache-coherency handling are platform-specific and easy to break if the descriptor or buffer assumptions change.

## Test/Build Signals
This file is brought in by the common Alchemy makefile and initialized at `subsys_initcall` level. Runtime success is indicated by a claimed DBDMA interrupt and working queue/complete behavior for DBDMA-based drivers.
