# Research: sources/linux/drivers/pcmcia/pxa2xx_base.c

## Purpose
Implements common PXA2xx PCMCIA socket support. It computes memory-controller timing values, provides socket resource ranges, installs PXA-specific callbacks into board `pcmcia_low_level` operations, and registers platform sockets with the shared SoC PCMCIA core.

## Important APIs/data structures
Key exported APIs are `pxa2xx_configure_sockets()`, `pxa2xx_drv_pcmcia_add_one()`, and `pxa2xx_drv_pcmcia_ops()`. Timing helpers convert nanosecond access requirements into MCxx setup/assert/hold fields. `struct skt_dev_info` and `struct soc_pcmcia_socket` come from `soc_common.h`.

## Control flow
Platform probe retrieves board low-level ops from platform data, rejects unsupported multi-slot PXA320 configurations, acquires a clock, installs PXA timing callbacks, allocates socket storage, initializes each socket with `soc_pcmcia_init_one()`, and calls `pxa2xx_drv_pcmcia_add_one()`. Add-one fills static PCMCIA, IO, attribute, and memory resource ranges before delegating to `soc_pcmcia_add_one()`. CPU frequency changes update timing before frequency increases and after decreases.

## Dependencies
Uses PXA SoC helpers from `linux/soc/pxa/cpu.h` and `linux/soc/pxa/smemc.h`, the common SoC PCMCIA layer, platform devices, clocks, and optional CPU frequency notifiers.

## Integration points
Board files such as `pxa2xx_sharpsl.c` create `"pxa2xx-pcmcia"` platform devices carrying `pcmcia_low_level` ops. This file supplies the processor-level timing/resource layer and relies on `soc_common.c` for PCMCIA core registration.

## Risks
Timing calculation depends on current memory clock and integer rounding; too-aggressive values can break cards. Static physical address partitioning assumes the PXA PCMCIA memory map and a maximum of two sockets, with PXA320 limited to one.

## Test/build signals
`fs_initcall()` registers the platform driver. Build requires PXA architecture support and common PCMCIA symbols. Runtime signals include successful platform probe, clock acquisition, resource requests, socket registration, and stable operation across CPU frequency changes.
