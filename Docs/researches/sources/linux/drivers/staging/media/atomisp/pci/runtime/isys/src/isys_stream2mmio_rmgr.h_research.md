# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_stream2mmio_rmgr.h

## Purpose
This private header defines resource accounting for stream2mmio SID allocation.

## Important APIs/data structures
`isys_stream2mmio_rsrc_t` contains an active SID bitset and an active count for one stream2mmio block.

## Control flow
The implementation scans available SIDs up to the per-block maximum, marks the chosen SID active, and clears it on release.

## Dependencies
It relies on CSS integer type aliases from the including source file.

## Integration points
`isys_stream2mmio_rmgr.c` implements the manager, and `virtual_isys.c` uses it during channel creation for each input port.

## Risks
The bitset does not record owners, so double release or release by the wrong stream must be prevented by stream lifecycle discipline.

## Test/build signals
Tests should exhaust all SIDs for each stream2mmio ID, release them, and confirm active counts return to zero.
