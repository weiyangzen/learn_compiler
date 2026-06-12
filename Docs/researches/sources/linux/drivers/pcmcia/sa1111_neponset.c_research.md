# Research: sources/linux/drivers/pcmcia/sa1111_neponset.c

## Purpose
Provides Neponset board-specific PCMCIA power control for SA1111 sockets using a Maxim MAX1600 power switch.

## Important APIs/data structures
Defines `neponset_pcmcia_ops` and `pcmcia_neponset_init()`. It stores a `struct max1600 *` in `skt->driver_data` and selects MAX1600 channel A or B by socket number.

## Control flow
Hardware init calls `max1600_init()` with the parent device, channel, and standard Intel code mode. Configure first applies generic SA1111 socket control and then calls `max1600_configure()` with requested Vcc/Vpp. Init installs SA11xx timing ops and registers two sockets via `sa1111_pcmcia_add()`.

## Dependencies
Depends on SA1111 generic support, SA11xx base helpers, machine detection through the generic SA1111 probe, and `max1600.h` power-switch APIs.

## Integration points
Selected by `sa1111_generic.c` when running on Assabet/Neponset. Generic SA1111 code handles status/interrupt/reset, while this file handles board-specific voltage rails.

## Risks
Socket B is CompactFlash with Vpp pins grounded according to comments; requests outside supported MAX1600/channel wiring depend on `max1600_configure()` failure behavior. Generic configure must succeed before power-switch updates occur.

## Test/build signals
Build requires Neponset/MAX1600 support. Runtime signals include successful MAX1600 initialization per socket, socket registration, and valid Vcc/Vpp programming during card insertion.
