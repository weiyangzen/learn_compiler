# Research: sources/linux/arch/mips/loongson2ef/common/serial.c

## Purpose
- Instantiates the primary serial8250 platform device with board-specific port type, IRQ, and clock values.

## Important APIs/Data Structures
- `uart8250_data[]` indexes per-machine serial parameters, switching between `UPIO_PORT` and `UPIO_MEM` layouts.
- `serial_init()` patches `mapbase`/`membase` or `iobase` using `loongson_uart_base` and registers a `serial8250` platform device.

## Control Flow
- The module init path selects the current machine slot, fills the address fields according to I/O type, appends a terminating empty port record, and registers the device.

## Dependencies
- Depends on `mips_machtype` from machine detection and the UART base prepared by `uart_base.c`.

## Integration Points
- Board type from `machtype.c` and base-address setup from `uart_base.c` combine here to produce the real console/tty device.

## Risks
- A wrong machine type or port style misconfigures the console immediately; the code assumes exactly one active port per board entry.

## Test/Build Signals
- Successful boot console output and a registered 8250 tty are the main signals; wrong IRQ or clock values show up as dead or garbled serial I/O.
