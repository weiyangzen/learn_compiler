# Research: sources/linux/drivers/tty/serial/milbeaut_usio.c

## Purpose
This file implements the Socionext Milbeaut USIO UART driver. It supports a configurable number of static ports, separate RX and TX IRQs, FIFO-based RX/TX, optional automatic flow control from devicetree, normal console output, and early console output.

## Important APIs and Data Structures
Ports live in the static `mlb_usio_ports[CONFIG_SERIAL_MILBEAUT_USIO_PORTS]` array, and RX/TX IRQ numbers are stored in `mlb_usio_irq[][2]`. `mlb_usio_ops` provides serial-core callbacks, `mlb_usio_uart_driver` registers `ttyUSI`, and optional `mlb_usio_console`/earlycon provide console paths.

## Control Flow
Probe gets and enables the clock, reads an `index` property, maps registers, looks up named `rx` and `tx` IRQs, fills the static port, and calls `uart_add_one_port()`. Startup requests both IRQs, applies optional auto-flow-control to ESCR, resets and enables FIFOs, clears status, and enables TX/RX. RX IRQ drains available data, handles parity/overrun/frame/break status, clears receive errors, refreshes FIFO interrupt settings, and pushes the tty buffer. TX IRQ sends `x_char` or FIFO data up to available FIFO space, toggles FIFO/TB interrupts, and wakes writers. Termios programs word length, parity, stop bit, flow-control bit, baud generator, FIFO reset, and read/ignore masks.

## Dependencies
The driver depends on platform devices, devicetree compatible `socionext,milbeaut-usio-uart`, named IRQ resources, clocks, MMIO byte/word accessors, serial core, tty flip buffers, and optional console/earlycon support.

## Integration Points
Devicetree supplies `index`, `rx` and `tx` interrupts, register resources, clock, and optional `auto-flow-control`. Serial devices appear as `ttyUSI`. Console setup mirrors devicetree auto-flow-control by selecting RTS/CTS flow for `uart_set_options()`.

## Risks
Probe does not validate that `index` is below `CONFIG_SERIAL_MILBEAUT_USIO_PORTS`, so a bad devicetree index can index outside static arrays. `platform_get_irq_byname()` results are stored without checking for negative errors before startup requests IRQs. Remove uses `pdev->id` to select the port, while probe uses the devicetree `index` property, which can mismatch. RX processing uses a small initial loop count and then replaces it from FIFO byte status only after an error path.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_MILBEAUT_USIO` and optional console configuration. Runtime signals include successful named IRQ requests, clock-derived baud generation, `ttyUSI` line registration at the configured index, RX/TX FIFO interrupt service, auto-flow-control behavior from devicetree or `CRTSCTS`, console/earlycon output, and correct cleanup of clock and UART registration on remove.
