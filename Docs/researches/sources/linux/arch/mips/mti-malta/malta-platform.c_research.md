# Research: sources/linux/arch/mips/mti-malta/malta-platform.c

## Purpose
Registers Malta platform devices, primarily serial ports, without relying on the generic 8250 platform probe order that would assign undesirable tty numbering.

## Important APIs/data structures
- `uart8250_data[]` describes two SuperIO UARTs plus the CBUS UART with board-specific clock, IRQ, I/O type, and flags.
- `malta_uart8250_device` packages those ports as a `serial8250` platform device.
- `malta_devices[]` currently contains the serial device.
- `malta_add_devices()` registers the array and is invoked via `device_initcall()`.

## Control flow
At device-init time the file registers the predefined platform devices. The main design choice is static enumeration of UART resources so the CBUS UART does not become `ttyS0`.

## Dependencies
Depends on serial 8250 platform structures, generic platform-device support, and Malta interrupt numbering from `maltaint.h`.

## Integration points
This plugs platform devices into the generic driver model after early Malta setup has configured I/O resources and interrupt routing.

## Risks
The static port ordering is intentional and user-visible. Changing it can break console expectations. The CBUS UART mapping also depends on endianness-sensitive `iotype` selection.

## Test/build signals
`device_initcall(malta_add_devices)` is the key runtime hook. Successful registration and expected `ttyS` numbering are the practical validation signals.
