# Research: sources/linux/drivers/gpu/host1x/hw/cdma_hw.c

## Purpose
Implements per-generation CDMA register operations instantiated by host1xXX init wrappers with `HOST1X_HW` set.

## Important APIs/data structures
Provides `host1x_cdma_ops` and `host1x_pushbuffer_ops`: start, stop, flush, freeze, resume, timeout init/destroy, timeout CPU increments, and push-buffer restart initialization.

## Control flow
Starting CDMA programs DMASTART/DMAPUT/DMAEND, resets GET, and clears DMASTOP. Flush advances DMAPUT when the software push pointer changed. Stop waits for the generic sync queue to empty. Timeout handling stops command processing, snapshots syncpoint state, freezes/tears down the channel, releases selected MLOCKs on HW >= 8, asks generic CDMA to repair the sync queue, then resumes from a chosen GET pointer.

## Dependencies
Depends on hardware register macros from the selected host1xXX hardware header, generic CDMA/channel/dev/debug helpers, and syncpoint increment/load routines.

## Integration points
Included directly by each `host1xXX.c` file, producing hardware-specific operation tables assigned to `struct host1x`.

## Risks
Conditional register paths differ for pre-HW6 global sync registers versus HW6+ channel-local registers. Timeout restart, GET/PUT programming, and MLOCK release offsets are hardware-sensitive.

## Test/build signals
Build matrix across host1x01/02/04/05/06/07/08 validates macro availability. Runtime signals include successful channel start/stop, timeout recovery logs, and no stuck DMA after suspend/resume.
