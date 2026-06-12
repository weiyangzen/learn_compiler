# Research: sources/linux/drivers/pcmcia/sa1111_jornada720.c

## Purpose
Implements Jornada 720 board-specific power control for SA1111 PCMCIA sockets.

## Important APIs/data structures
Defines `jornada720_pcmcia_ops`, `struct jornada720_data`, and `pcmcia_jornada720_init()`. It uses two GPIO descriptors per socket: power and 3V select.

## Control flow
Hardware init allocates per-socket driver data and obtains GPIOs named by socket (`s0-power`, `s0-3v`, `s1-power`, `s1-3v`). Configure maps requested Vcc to GPIO bitmap values, validates that Vpp equals Vcc or zero, calls generic `sa1111_pcmcia_configure_socket()`, then applies GPIO outputs. Board init tweaks `GRER`, installs SA11xx timing ops, and registers two sockets through `sa1111_pcmcia_add()`.

## Dependencies
Depends on GPIO descriptor APIs, Jornada/SA1100 hardware headers, SA1111 generic support, and SA11xx base resource/timing helpers.

## Integration points
Selected from `sa1111_generic.c` when `machine_is_jornada720()` is true. It supplies power policy while generic SA1111 code supplies status, reset, interrupts, and registration.

## Risks
Socket 1 treats both 3.3V and 5V as the same GPIO state, with a source comment questioning whether the 3V line has effect. Unsupported Vpp returns `-EPERM`. The direct `GRER` modification is called out as a FIXME.

## Test/build signals
Build requires Jornada720/SA1111 support. Runtime signals include successful GPIO lookup, two socket registration, configure log messages, and correct card power selection.
