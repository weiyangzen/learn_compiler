# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_stream2mmio.c

## Purpose
Defines per-Stream2MMIO SID capacity for ISP2401 input-system instances.

## Important APIs/Data Structures
Defines `N_STREAM2MMIO_SID_PROCS` with full SID count for instance 0 and four SIDs for instances 1 and 2.

## Control Flow
No dynamic flow; constant topology data only.

## Dependencies
Depends on `isys_stream2mmio.h`.

## Integration Points
Used by Stream2MMIO configuration to bound SID loops and validate stream routing.

## Risks
Incorrect SID limits can skip streams or address nonexistent SID registers.

## Test/Build Signals
Build confirms extern definition. Runtime signal is successful stream-to-MMIO routing for all expected SIDs.
