# Research: sources/linux/drivers/tty/serial/8250/8250_accent.c

## Purpose
Registers static platform data for Accent Async ISA-style 8250 serial cards.

## Important APIs/Data Structures
`accent_data` is a terminated `struct plat_serial8250_port` array describing two I/O ports at `0x330` and `0x338`, both on IRQ 4. `accent_device` is a `platform_device` named `serial8250` with ID `PLAT8250_DEV_ACCENT`.

## Control Flow
`accent_init()` registers the platform device at module init. The generic 8250 platform driver consumes the platform data and registers the actual tty ports.

## Dependencies
Depends on platform device registration, `linux/serial_8250.h`, and local `SERIAL8250_PORT()` macros from `8250.h`.

## Integration Points
Integrates only through the generic `serial8250` platform-device path. It does not directly call `serial8250_register_8250_port()`.

## Risks
Static legacy I/O addresses and shared IRQ assumptions can conflict with other ISA hardware if loaded on unsuitable systems. There is no module exit unregister path in this file.

## Test/Build Signals
Build when the Accent module is selected. Runtime signal is successful `platform_device_register()` followed by generic 8250 probing of two ports.
