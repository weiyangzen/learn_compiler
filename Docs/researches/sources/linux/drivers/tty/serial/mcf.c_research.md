# Research: sources/linux/drivers/tty/serial/mcf.c

## Purpose
This file implements the Freescale ColdFire internal UART serial driver. It registers platform-data-described UARTs as `ttyS` ports, handles ColdFire-specific UART registers, supports console output, optional RS-485 RTS behavior, and board-specific GPIO DTR/DCD hooks.

## Important APIs and Data Structures
`struct mcf_uart` wraps `struct uart_port` with cached modem signals and an interrupt mask mirror. Static `mcf_ports[10]` provides all possible ports. The main surfaces are `mcf_uart_ops`, `mcf_driver`, `mcf_platform_driver`, and optional `mcf_console`. Board-specific macros `mcf_getppdcd()`, `mcf_getppdtr()`, and `mcf_setppdtr()` are weakly stubbed when absent.

## Control Flow
Probe reads `struct mcf_platform_uart` platform data entries until a zero mapbase, initializes each `uart_port`, attaches RS-485 callbacks, and registers with serial core. `config_port()` sets type/FIFO size, clears the interrupt mask, and requests the IRQ. Startup resets RX/TX, enables transmitter and receiver, and enables RX-ready interrupts. Interrupt handling masks status with the cached IMR, drains RX with error accounting and sysrq handling, and fills TX while ready. Termios computes ColdFire baud registers from `MCF_BUSCLK`, programs mode registers, optional hardware flow control, optional RS-485 TXRTS, and re-enables RX/TX.

## Dependencies
The file depends on ColdFire architecture headers, board/platform data, MMIO byte accessors, serial core, tty flip buffers, interrupt APIs, and optional console configuration. It is tightly coupled to `asm/mcfuart.h`, `asm/mcfsim.h`, and platform data rather than devicetree.

## Integration Points
The platform driver binds to `mcfuart`. Serial core exposes ports through the shared `ttyS` namespace. Console output uses `CONFIG_SERIAL_MCF_BAUDRATE` defaults. RS-485 configuration is integrated through `port->rs485_config` and `mcf_rs485_supported`.

## Risks
IRQ request occurs in `config_port()` and there is no corresponding `free_irq()` in release/remove, so lifecycle differs from many serial drivers. The FIXME in `mcf_set_termios()` notes incomplete initialization of `read_status_mask` and `ignore_status_mask`, which affects error filtering. Platform data is mandatory and no explicit bounds check is made for absent platform data. Remove iterates all static ports and calls `uart_remove_one_port()` regardless of whether each was registered.

## Test and Build Signals
Build signals require ColdFire architecture support and `CONFIG_SERIAL_MCF`; console builds require `CONFIG_SERIAL_MCF_CONSOLE`. Runtime signals include platform-data enumeration, successful IRQ attachment in config, RX/TX interrupt activity, correct baud on M5272 and non-M5272 variants, GPIO-backed modem signal behavior on boards that define the macros, and RS-485 RTS negation after transmit completion.
