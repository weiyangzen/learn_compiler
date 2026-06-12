# Research: sources/linux/drivers/tty/serial/bcm63xx_uart.c

## Purpose
This file implements the Linux serial-core driver for the Broadcom BCM63xx integrated UART. It supports two UART instances, normal TTY operation, console output, console polling, and an OF early console for `"brcm,bcm6345-uart"`.

## Important APIs and Data Structures
The driver keeps a static `struct uart_port ports[BCM63XX_NR_UARTS]` table and registers it through `struct uart_driver bcm_uart_driver`. The `bcm_uart_ops` table provides serial-core callbacks for transmit/receive control, modem control, break handling, termios updates, resource verification, and optional poll operations. Register access is centralized in `bcm_uart_readl()` and `bcm_uart_writel()`, and interrupt masks such as `UART_RX_INT_MASK`, `UART_TX_INT_MASK`, and `UART_EXTINP_INT_MASK` define the hardware event groups.

## Control Flow
`bcm_uart_probe()` resolves the line from platform id or devicetree aliases, maps MMIO, obtains the IRQ and reference clock, initializes `uart_port`, and calls `uart_add_one_port()`. `bcm_uart_startup()` disables the UART, masks interrupts, flushes FIFOs, programs FIFO thresholds and RX timeout, requests the IRQ, enables RX interrupts, and starts RX/TX clocks. `bcm_uart_interrupt()` dispatches RX FIFO draining to `bcm_uart_do_rx()`, TX FIFO filling to `bcm_uart_do_tx()`, and modem edge changes to serial-core helpers. `bcm_uart_set_termios()` waits briefly for TX idle, disables and flushes the UART, programs frame format and baud divisor, updates read/ignore masks, then re-enables the port.

## Dependencies
The file depends on Linux platform-device probing, OF aliases and compatible matching, the clock framework, serial core, TTY flip buffers, sysrq support, optional console polling, and BCM63xx register definitions from `<linux/serial_bcm63xx.h>`.

## Integration Points
The driver exposes devices as `ttyS` via `TTY_MAJOR` minor 64 and integrates with serial core through `uart_register_driver()`. Console integration is provided by `bcm63xx_console`, `console_initcall()`, `uart_console_write()`, and `OF_EARLYCON_DECLARE()`. Platform integration uses the `"bcm63xx_uart"` driver name and the `"brcm,bcm6345-uart"` OF compatible.

## Risks
Hardware flow control is noted as untested in the file header. Termios changes deliberately drain for only three 10 ms attempts before reprogramming, so slow or blocked TX can still be disrupted. The driver assumes two ports and fixed FIFO size, so incorrect aliases or platform ids are rejected. The console write path spin-waits for TX empty and optionally CTS, which can delay printk paths if hardware status does not change.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_SERIAL_BCM63XX` and optional `CONFIG_SERIAL_BCM63XX_CONSOLE` or `CONFIG_CONSOLE_POLL`. Runtime signals include successful `uart_add_one_port()`, working RX/TX interrupts, correct baud/frame changes through termios, modem CTS/DCD notifications, `ttyS` console output, and earlycon output with `earlycon` or devicetree chosen stdout using the BCM63xx compatible.
