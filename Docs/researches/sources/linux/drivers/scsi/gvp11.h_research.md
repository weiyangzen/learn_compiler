# Research: sources/linux/drivers/scsi/gvp11.h

## Purpose
This header defines constants and register layout for the GVP Series II SCSI controller used by `gvp11.c`.

## Important APIs/Data Structures
`CMD_PER_LUN` and `CAN_QUEUE` provide default SCSI queue limits. `GVP11_XFER_MASK` identifies DMA address bits that cannot be used directly. `struct gvp11_scsiregs` maps the controller's padded register layout, including DMA control, WD33C93 SASR/SCMD registers, bank/address registers, start/stop DMA, and secret initialization registers. `GVP11_DMAC_*` bits describe DMA controller status/control flags.

## Control Flow
The driver maps Zorro memory to `struct gvp11_scsiregs`, initializes secret registers, polls `CNTR`, programs `ACR`/`BANK`, starts/stops DMA, and checks interrupt-pending/control bits with these definitions.

## Dependencies
The header depends on Linux integer types and the Amiga/Zorro hardware layout expected by `gvp11.c`.

## Integration Points
`gvp11.c` uses this header for all direct hardware register access and queue template defaults.

## Risks
The structure relies on exact padding and volatile register widths. Any layout change would program wrong hardware offsets. The DMA mask is central to safe direct-DMA decisions.

## Test/Build Signals
Builds validate field names. Runtime signals include successful WD33C93 register access, DMA start/stop behavior, and interrupt-pending bit handling.
