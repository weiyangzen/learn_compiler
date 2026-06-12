# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_dma_rmgr.c

## Purpose
This file implements allocation and release of ISYS2401 DMA channels.

## Important APIs/data structures
The static `isys_dma_rsrc[N_ISYS2401_DMA_ID]` array stores active bitsets. Public APIs initialize/uninitialize it and acquire/release channels through `ia_css_isys_dma_channel_rmgr_*`.

## Control flow
Acquire selects the resource entry for `dma_id`, checks `num_active` against `N_ISYS2401_DMA_CHANNEL_PROCS[dma_id]`, scans channel IDs for a clear bit, sets it, writes the chosen channel, and increments active count. Release validates the channel against the per-DMA maximum, clears the bit if set, and decrements active count.

## Dependencies
It depends on ISYS constants, bit operations, assertion support, and `isys_dma_rmgr.h`.

## Integration points
`virtual_isys.c` uses this manager when creating image and metadata channels, and `isys_init.c` initializes it for ISP2401.

## Risks
The init/uninit code zeros only `sizeof(isys_dma_rsrc_t)` rather than the full array size, leaving a risk that only the first entry is reset if there are multiple DMA IDs. No locking protects the static resource table.

## Test/build signals
Tests should explicitly verify init clears every DMA ID, not just index zero, then exercise full acquire/release cycles and invalid DMA/channel handling.
