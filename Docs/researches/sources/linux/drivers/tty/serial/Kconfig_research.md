# Research: sources/linux/drivers/tty/serial/Kconfig

## Purpose
This file defines the top-level Linux serial-driver configuration menu. It sources the 8250 submenu, declares common serial core and console symbols, and exposes non-8250 UART drivers, including the Altera JTAG UART and Altera soft UART covered by this work item.

## Important APIs And Data Structures
- The whole menu depends on `HAS_IOMEM`, so most serial drivers require memory-mapped I/O support.
- `SERIAL_EARLYCON`, `SERIAL_CORE`, `SERIAL_CORE_CONSOLE`, and `CONSOLE_POLL` are common symbols used by many drivers.
- `source "drivers/tty/serial/8250/Kconfig"` imports the 8250/16550 configuration namespace.
- `SERIAL_ALTERA_JTAGUART`, `SERIAL_ALTERA_JTAGUART_CONSOLE`, and `SERIAL_ALTERA_JTAGUART_CONSOLE_BYPASS` configure the JTAG UART driver, console support, earlycon support, and optional nonblocking console bypass behavior.
- `SERIAL_ALTERA_UART`, `SERIAL_ALTERA_UART_MAXPORTS`, `SERIAL_ALTERA_UART_BAUDRATE`, and `SERIAL_ALTERA_UART_CONSOLE` configure the Altera softcore UART driver, static port count, default baud rate, console support, and earlycon support.

## Control Flow
Kconfig first exposes common earlycon support, then loads the complete 8250 submenu. The rest of the file enumerates non-8250 drivers and console companion options. Selecting a concrete UART driver usually selects `SERIAL_CORE`; selecting a console option usually selects `SERIAL_CORE_CONSOLE` and often `SERIAL_EARLYCON`. The resulting symbols drive object selection in `drivers/tty/serial/Makefile`.

## Dependencies
- Architecture, bus, and subsystem symbols gate individual drivers, including `ARM_AMBA`, `COMMON_CLK`, `OF`, `SPI`, `I2C`, `PCI`, and many SoC symbols.
- The Altera JTAG UART and Altera UART entries themselves only select `SERIAL_CORE`; their console options require the driver built in with `=y`.
- Deprecated PXA symbols interact with the 8250 submenu by selecting `SERIAL_8250_PXA` and `SERIAL_8250_CONSOLE` when the 8250 driver is built in.

## Integration Points
- The Makefile consumes these symbols to build `altera_jtaguart.o`, `altera_uart.o`, `earlycon.o`, serial core composites, and many other UART drivers.
- Console option names determine whether the driver source compiles console and earlycon paths.
- `SERIAL_ALTERA_UART_MAXPORTS` and `SERIAL_ALTERA_UART_BAUDRATE` are compiled directly into `altera_uart.c`.
- `SERIAL_ALTERA_JTAGUART_CONSOLE_BYPASS` changes blocking behavior in the JTAG UART console write path.

## Risks
- Console options commonly require the corresponding driver to be built in; setting the driver to module disables console selection and can surprise users expecting boot output.
- The top-level menu depends on `HAS_IOMEM`, so serial drivers that might not need normal MMIO are still hidden without it.
- Static port-count symbols such as `SERIAL_ALTERA_UART_MAXPORTS` influence array sizes and allowed platform IDs at compile time.
- Broad `COMPILE_TEST` use in unrelated entries increases build coverage but can surface missing dependencies across architectures.

## Test/Build Signals
- Build signal: enabling `SERIAL_ALTERA_JTAGUART` should build `altera_jtaguart.o`; enabling its console option should compile console and `OF_EARLYCON_DECLARE()` code.
- Build signal: enabling `SERIAL_ALTERA_UART` should build `altera_uart.o` with an array sized by `CONFIG_SERIAL_ALTERA_UART_MAXPORTS`.
- Build signal: enabling `SERIAL_ALTERA_UART_CONSOLE` should select earlycon and serial-core console support.
- Build signal: the 8250 submenu must remain reachable through the `source` statement, and top-level Makefile object mappings should match the symbols defined here.
