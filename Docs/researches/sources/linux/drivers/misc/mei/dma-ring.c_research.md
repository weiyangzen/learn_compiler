# Research: sources/linux/drivers/misc/mei/dma-ring.c

## Purpose
This file manages MEI DMA ring buffers and slot-based ring read/write operations used for larger host/firmware transfers.

## Important APIs/Data Structures
`struct mei_dma_dscr` descriptors in `dev->dr_dscr[]` represent host, device, and control buffers. `struct hbm_dma_ring_ctrl` stores read/write indices. Public functions allocate/free descriptor buffers, reset control state, test allocation, compute empty slots, and read/write ring data.

## Control Flow
Allocation validates power-of-two descriptor sizes and uses `dmam_alloc_coherent()` against the parent device. Reset zeros the control block. Reads compute device-buffer depth, mask the read index, optionally copy wrapped data into the caller buffer, then advances `dbuf_rd_idx`. Writes compute host-buffer depth, copy wrapped data into the host ring, and advances `hbuf_wr_idx`. Empty-slot calculation compares host read/write indices.

## Dependencies
It depends on coherent DMA mapping, MEI descriptor layout in `mei_dev.h`, HBM DMA control structures, and helper conversions between bytes and 32-bit slots.

## Integration Points
`client.c` calls ring empty/write paths when fragmenting MEI messages through DMA. Transport/HBM setup must size descriptors before allocation.

## Risks
Ring sizes must be powers of two; otherwise allocation returns an error. Index arithmetic assumes slot units and power-of-two masking. Incorrect firmware-maintained indices could lead to stale data, dropped data, or overwrite.

## Test/Build Signals
Allocation success means descriptor virtual addresses are non-NULL. Functional signals include correct wraparound reads/writes, empty slot accounting, and clean managed DMA release on device teardown.
