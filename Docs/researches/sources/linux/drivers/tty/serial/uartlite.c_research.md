# Research: sources/linux/drivers/tty/serial/uartlite.c

## Purpose
Implements the Xilinx UARTLite serial controller driver. It supports configurable port count through `CONFIG_SERIAL_UARTLITE_NR_UARTS`, big- or little-endian register access detection, interrupt-driven RX/TX, optional console and earlycon support, OF/platform probing, clocks, and runtime/system power management.

## Important APIs/Data Structures
`struct uartlite_data` stores per-device register operations, optional clock, synthesized baud rate, and supported cflags. `struct uartlite_reg_ops` abstracts endian-specific `in`/`out` operations. `ulite_ports[]` is the fixed serial-core port array, and `ulite_uart_driver` registers device name `ttyUL`. Key functions are `ulite_receive()`, `ulite_transmit()`, `ulite_isr()`, `ulite_set_termios()`, `ulite_request_port()`, `ulite_assign()`, `ulite_probe()`, console helpers, earlycon setup, and PM callbacks.

## Control Flow
Module init registers the `uart_driver`, then the platform driver. Probe allocates `uartlite_data`, reads OF properties for port number, `current-speed`, parity, and data bits, obtains MMIO/IRQ resources and the optional `s_axi_aclk`, enables runtime PM, and calls `ulite_assign()`. Assignment chooses a free line if needed, initializes the `uart_port`, and calls `uart_add_one_port()`, which triggers resource request/configuration.

`ulite_request_port()` reserves and maps the 16-byte register region, defaults to big-endian access, resets TX, reads status, and switches to little-endian if the expected TX-empty bit is not observed. Startup enables the clock, requests a shared rising-edge IRQ, resets FIFOs, and enables interrupts. The ISR loops while RX or TX work is done; RX maps parity/frame/overrun status to tty flags and TX writes either `x_char` or kfifo data while the FIFO is not full.

## Dependencies
Depends on serial core, tty flip buffers, platform bus, OF properties, optional common clock, PM runtime, console/earlycon infrastructure, and register IO/poll helpers. Hardware configuration such as baud and parity is synthesized into the UARTLite IP and supplied through device tree rather than dynamically programmed by the driver.

## Integration Points
Binds to `xlnx,opb-uartlite-1.00.b` and `xlnx,xps-uartlite-1.00.a`, plus `MODULE_ALIAS("platform:uartlite")`. Provides `ttyUL` devices, major 204/minor 187 for up to four ports or dynamic allocation for larger configured counts. Console support uses `console_port`, `uart_console_write()`, and `uart_set_options()`. Earlycon declarations cover command-line and OF early console names.

## Risks
`ulite_startup()` enables the clock before `request_irq()` and returns directly on IRQ failure without disabling the clock, so an error path can leak an enabled clock. Remove disables/unprepares the clock before `ulite_release()`, while serial-core removal may still call port release paths that touch mapped state depending on ordering. Endianness detection relies on reset/status behavior and may fail on broken or partially clocked hardware. Termios cannot actually change baud or format beyond reflecting synthesized hardware capabilities.

## Test/Build Signals
Build depends on UARTLite serial config and configured port count. Useful runtime signals include OF property parsing success, `/dev/ttyUL*` creation, endian detection via TX-empty status, RX parity/frame/overrun accounting, TX wakeups, console and earlycon output, runtime autosuspend/resume clock transitions, and clean unregister on module exit.
