# Research: sources/linux/drivers/tty/serial/8250/8250_fourport.c

## Purpose
This file registers legacy AST Fourport serial cards as static 8250 platform data. It is a small board-description module, not a UART implementation.

## Important APIs/Data Structures
`SERIAL8250_FOURPORT()` wraps `SERIAL8250_PORT_FLAGS()` with the `UPF_FOURPORT` flag. `fourport_data[]` describes eight possible ports across two I/O base groups, using IRQ 9 for `0x1a0` through `0x1b8` and IRQ 5 for `0x2a0` through `0x2b8`. `fourport_device` is named `"serial8250"` with id `PLAT8250_DEV_FOURPORT`.

## Control Flow
`fourport_init()` registers the platform device during module initialization. The generic 8250 platform driver then consumes the platform data and registers each port. No device-specific interrupt, termios, or PM callbacks are implemented here.

## Dependencies
The file depends on the 8250 platform-data interface in `linux/serial_8250.h`, module init support, and platform IDs from `8250.h`.

## Integration Points
The integration point is the generic 8250 platform driver. The `UPF_FOURPORT` flag allows the common 8250 code to handle board-specific interrupt behavior for Fourport hardware.

## Risks
All resources are hard-coded. Incorrect loading on systems without the card or with resource conflicts could create invalid ttyS devices or contend for legacy I/O regions and IRQs.

## Test/Build Signals
Build validation is module compilation. Runtime validation is platform-device registration and creation of the expected ttyS ports with `UPF_FOURPORT`, correct I/O addresses, and IRQs.
