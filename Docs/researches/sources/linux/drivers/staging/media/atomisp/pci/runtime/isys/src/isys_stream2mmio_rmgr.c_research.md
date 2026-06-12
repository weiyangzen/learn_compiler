# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_stream2mmio_rmgr.c

## Purpose
This file implements allocation and release of stream2mmio stream IDs for virtual input-system channels.

## Important APIs/data structures
The static `isys_stream2mmio_rsrc[N_STREAM2MMIO_ID]` array stores `active_table` and `num_active` per stream2mmio block. Public functions initialize/uninitialize, acquire, and release SIDs.

## Control flow
Acquire validates the block and output pointer, loads the per-block SID maximum from `N_STREAM2MMIO_SID_PROCS`, scans from `STREAM2MMIO_SID0_ID`, sets the first free bit, returns it, and increments `num_active`. Release clears a valid active SID bit and decrements `num_active`.

## Dependencies
It depends on ISYS declarations, bit operations, stream2mmio constants, and assertion support.

## Integration points
`virtual_isys.c` uses this through small wrapper functions while creating/destroying channels.

## Risks
The manager uses global static state without locking. It assumes callers release the exact SID acquired for the same stream2mmio block.

## Test/build signals
Tests should cover per-block SID exhaustion, invalid block and null pointer handling, double release, and reuse after release.
