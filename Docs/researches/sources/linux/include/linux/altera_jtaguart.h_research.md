# Research: sources/linux/include/linux/altera_jtaguart.h

## Purpose
This header defines platform data for the Altera JTAG UART driver and its assigned major/minor device numbers.

## Important APIs/Data Structures
It defines `ALTERA_JTAGUART_MAJOR`, `ALTERA_JTAGUART_MINOR`, and `struct altera_jtaguart_platform_uart` with physical base address and IRQ.

## Control Flow
Platform setup code passes base address and interrupt data to the driver, which maps registers and registers the character/TTY device.

## Dependencies
It depends only on standard integer-compatible C types.

## Integration Points
Board/platform code and the Altera JTAG UART driver share this platform-data contract.

## Risks
Incorrect base address or IRQ prevents console/UART operation. Static major/minor values can conflict if registration assumptions change.

## Test/Build Signals
Signals include driver build, platform-device probe, interrupt-driven I/O, and character device registration.
