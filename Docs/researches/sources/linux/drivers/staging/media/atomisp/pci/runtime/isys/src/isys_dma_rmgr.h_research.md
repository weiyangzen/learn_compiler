# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_dma_rmgr.h

## Purpose
This private header defines the small per-DMA resource accounting object for ISYS2401 DMA channel allocation.

## Important APIs/data structures
`isys_dma_rsrc_t` contains an `active_table` bitset and `num_active` count for one DMA engine.

## Control flow
The implementation uses the bitset to find free channels and the counter to compare against the maximum number of channel processors for a DMA ID.

## Dependencies
It relies on CSS integer types from the including source.

## Integration points
`isys_dma_rmgr.c` owns the resource array. `virtual_isys.c` calls the public ISYS DMA acquire/release API while creating and destroying input-system channels.

## Risks
The structure has no locking or ownership metadata, so double release or concurrent acquisition must be prevented externally.

## Test/build signals
Tests should acquire all channels per DMA ID, verify exhaustion, release each channel, and confirm re-acquisition uses cleared bits.
