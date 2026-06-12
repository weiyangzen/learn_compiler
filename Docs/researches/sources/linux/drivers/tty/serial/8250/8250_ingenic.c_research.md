# Research: sources/linux/drivers/tty/serial/8250/8250_ingenic.c

## Purpose
This driver supports Ingenic SoC UARTs through the 8250 core, including early console support, clock enablement, nonstandard register bit handling, and SoC-specific FIFO sizing.

## Important APIs/Data Structures
`struct ingenic_uart_config` supplies `tx_loadsz` and `fifosize` per compatible. `struct ingenic_uart_data` stores module and baud clocks plus the registered line. Early console helpers program the UART directly before the normal driver is available. `ingenic_uart_serial_out()` and `ingenic_uart_serial_in()` translate non-16550 bits such as `UART_FCR_UME`, `UART_MCR_MDCE`, and `UART_MCR_FCM`.

## Control Flow
Earlycon setup reads the external oscillator from the boot FDT, adjusts JZ4750-class clocking if needed, programs divisor/FIFO/MCR registers, and replaces the console write hook. Platform probe matches SoC data, maps registers, installs custom serial I/O callbacks, reads port properties, enables `module` and `baud` clocks, sets `uartclk`, registers the 8250 port, and stores the line. Remove unregisters the line and disables clocks.

## Dependencies
The file depends on OF platform matching, earlycon infrastructure, libfdt boot parameters, common clock APIs, 8250 core registration, and UART register definitions.

## Integration Points
It integrates with `OF_EARLYCON_DECLARE()` for several Ingenic compatibles and with `serial8250_register_8250_port()` for normal runtime. Device tree compatible strings select FIFO depth and load size.

## Risks
Clock assumptions are critical for early console baud programming. The serial-in/out wrappers intentionally hide Ingenic-only bits from the 8250 core; mistakes could disable the UART module or modem-control behavior. Probe must unwind both clocks on registration failure.

## Test/Build Signals
Build with the Ingenic 8250 option and early console support if needed. Runtime signals include working earlycon output, successful clock acquisition for `"module"` and `"baud"`, correct FIFO sizing per SoC, and ttyS registration/removal without leaked enabled clocks.
