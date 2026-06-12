# Research: sources/linux/drivers/pcmcia/sa11xx_base.c

## Purpose
Provides common SA11xx processor-level PCMCIA timing, resource, and probe helpers used by SA1100/SA1110 board drivers.

## Important APIs/data structures
Exports `sa11xx_drv_pcmcia_add_one()`, `sa11xx_drv_pcmcia_ops()`, and `sa11xx_drv_pcmcia_probe()`. Uses `struct soc_pcmcia_timing`, `struct skt_dev_info`, `struct soc_pcmcia_socket`, and MECR bit helpers from `sa11xx_base.h`.

## Control flow
Timing setup reads requested IO/memory/attribute timings, converts them to MECR bus-size wait states using board or default `get_timing`, and writes MECR under interrupt disable. Add-one fills fixed SA11xx PCMCIA resource windows and delegates socket registration to `soc_pcmcia_add_one()`. Probe acquires a clock, augments board ops, allocates socket array storage, initializes each socket, and rolls back registered sockets on failure. CPU frequency changes update MECR before speeding up and after slowing down.

## Dependencies
Depends on SA11xx machine hardware definitions, clock framework, optional CPU frequency notifications, Linux resource APIs, and the common SoC PCMCIA core.

## Integration points
Board files pass `pcmcia_low_level` callbacks into this layer. This layer supplies timing/resource mechanics and relies on `soc_common.c` for Card Services callbacks.

## Risks
MECR is a shared processor register, so per-socket updates must preserve unrelated socket fields. Timing math uses integer approximations and board hooks may override defaults. Static address ranges assume SA11xx PCMCIA memory layout.

## Test/build signals
Build requires SA11xx PCMCIA configuration. Runtime signals include clock acquisition, MECR debug timing, resource claims, socket registration, and correct behavior after CPU frequency transitions.
