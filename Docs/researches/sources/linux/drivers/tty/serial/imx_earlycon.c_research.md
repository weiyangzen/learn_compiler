# Research: sources/linux/drivers/tty/serial/imx_earlycon.c

## Purpose
This file provides the early console implementation for i.MX UART hardware before the full `imx.c` serial driver is probed. It supplies a minimal write-only earlycon path for compatible devicetree UART nodes.

## Important APIs and Data Structures
The file uses `struct earlycon_device`, `struct console`, and `struct uart_port` from serial core. `imx_uart_console_early_putchar()` polls the `IMX21_UTS` register for `UTS_TXFULL` and writes bytes to `URTX0`. `imx_console_early_setup()` validates the early-mapped `membase` and installs `imx_uart_console_early_write()` as the console write callback.

## Control Flow
Earlycon setup is declared for `fsl,imx6q-uart` and `fsl,imx21-uart`. During early boot, the OF earlycon framework calls `imx_console_early_setup()`. If the boot firmware or early mapping code supplied a valid MMIO base, the setup function assigns the console write method. Each console write delegates to `uart_console_write()`, which handles newline expansion and calls the polling putchar helper for each byte.

## Dependencies
The file depends on earlycon infrastructure, devicetree compatible matching, relaxed MMIO accessors, serial-core console helpers, and the i.MX21-style UART transmit/test register offsets. It intentionally does not depend on clocks, IRQs, DMA, TTY state, or the full platform driver.

## Integration Points
This early console is an early-boot companion to `imx.c`. It is selected through devicetree `stdout-path` or earlycon boot arguments for supported compatibles and hands off later to the regular `ttymxc` console when the full driver initializes.

## Risks
Only the i.MX21-style `UTS` offset is used, so this file is not suitable for i.MX1-style early console hardware. The code assumes the UART is already clocked and configured by firmware or earlier boot code. Because it spins until TX space is available, a disabled or inaccessible UART can stall early boot output.

## Test and Build Signals
Build coverage requires early console and OF earlycon support with this object included. Runtime signals include visible early boot messages on `fsl,imx6q-uart` or `fsl,imx21-uart`, no `-ENODEV` setup failure, and later handoff to the normal i.MX serial console without garbled output.
