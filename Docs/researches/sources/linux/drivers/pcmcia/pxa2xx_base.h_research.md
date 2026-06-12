# Research: sources/linux/drivers/pcmcia/pxa2xx_base.h

## Purpose
Declares the public PXA2xx PCMCIA helper functions used by board-specific socket drivers.

## Important APIs/data structures
Exports prototypes for `pxa2xx_drv_pcmcia_add_one()`, `pxa2xx_drv_pcmcia_ops()`, and `pxa2xx_configure_sockets()`. These functions operate on `struct soc_pcmcia_socket`, `struct pcmcia_low_level`, and `struct device`.

## Control flow
No executable flow is present. Board code includes this header, prepares low-level socket callbacks, and lets `pxa2xx_base.c` add processor-specific timing and resource behavior.

## Dependencies
Requires declarations for the SoC PCMCIA socket types from included translation units. It is intentionally minimal and leaves full structure definitions to `soc_common.h` and PCMCIA headers.

## Integration points
The header forms the interface between PXA board glue and the PXA core socket driver. It prevents board files from needing direct knowledge of PXA memory-controller timing internals.

## Risks
Because this header only contains prototypes, mismatches would appear as compile or link failures. API changes in `soc_common` or `pcmcia_low_level` must be reflected in callers and in `pxa2xx_base.c`.

## Test/build signals
Successful builds of PXA board PCMCIA files and `pxa2xx_base.c` validate the declared API. Runtime validation is through platform socket registration.
