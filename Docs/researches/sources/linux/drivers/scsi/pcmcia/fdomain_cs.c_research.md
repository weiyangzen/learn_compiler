# Research: sources/linux/drivers/scsi/pcmcia/fdomain_cs.c

## Purpose
`fdomain_cs.c` provides PCMCIA glue for Future Domain-compatible SCSI cards. It allocates PCMCIA I/O/IRQ resources and delegates controller creation and destruction to the shared Future Domain SCSI core.

## Important APIs/Data Structures
- `fdomain_config_check()` sets 10 I/O lines, enforces `FDOMAIN_REGION_SIZE`, and requests I/O space.
- `fdomain_probe()` performs PCMCIA configuration, enables the device, reserves the I/O region, and calls `fdomain_create()`.
- `fdomain_remove()` calls `fdomain_destroy()`, releases the region, and disables the device.
- `fdomain_ids` lists IBM, generic SCSI PCMCIA, and Simple Technology product IDs.

## Control Flow
Probe sets `CONF_ENABLE_IRQ | CONF_AUTO_SET_IO`, loops configurations through `fdomain_config_check()`, enables the card, explicitly reserves the selected I/O region, creates a host with initiator ID 7, and stores the host in `link->priv`. Failures release the region and/or disable the device. Remove reverses the sequence.

## Dependencies
The file depends on PCMCIA core APIs, SCSI host APIs, and `fdomain.h` for `FDOMAIN_REGION_SIZE`, `fdomain_create()`, and `fdomain_destroy()`.

## Integration Points
The `pcmcia_driver` named `fdomain_cs` binds product IDs to the probe/remove callbacks. `select SCSI_FDOMAIN` in Kconfig ensures the shared Future Domain support is available.

## Risks
- Resource ownership is split between PCMCIA allocation and explicit `request_region()`, so unwind order matters.
- The initiator ID is hard-coded to 7.
- No suspend/resume callbacks are provided in this file.

## Test/Build Signals
Build success requires the Future Domain core headers and selected support. Runtime signals are successful PCMCIA configuration, I/O region reservation, non-null `fdomain_create()`, and clean remove without leaked regions.
