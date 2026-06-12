# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/virtual_isys.h

## Purpose
This private header defines stream2mmio command tokens used by virtual ISYS channel configuration.

## Important APIs/data structures
It defines `_STREAM2MMIO_CMD_TOKEN_STORE_PACKETS` and `_STREAM2MMIO_CMD_TOKEN_SYNC_FRAME`, used as stream2mmio store and synchronization commands.

## Control flow
The constants are written into `ibuf_ctrl_cfg.stream2mmio_cfg` during virtual stream configuration calculation.

## Dependencies
There are no external type dependencies beyond normal preprocessing.

## Integration points
`virtual_isys.c` includes this header and assigns these command values in `calculate_ibuf_ctrl_cfg()`.

## Risks
The constants are protocol values; changing them without matching firmware/input-system expectations would break packet storage or frame synchronization.

## Test/build signals
Build coverage verifies inclusion. Configuration tests should confirm calculated stream2mmio commands contain the expected token values for normal and metadata channels.
