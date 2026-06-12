# Research: sources/linux/drivers/tty/serial/tegra-tcu.c

## Purpose
This file implements the NVIDIA Tegra Combined UART (TCU) driver that transports UART data through mailbox channels rather than a traditional UART register block. It provides a single `ttyTCU` port, optional console support, mailbox-backed TX/RX, and devicetree platform binding.

## Important APIs and Data Structures
`struct tegra_tcu` contains an embedded `uart_driver`, optional `console`, `uart_port`, TX/RX `mbox_client`s, and TX/RX mailbox channels. Encoding macros pack up to three data bytes and a byte count into one mailbox word. `tegra_tcu_uart_ops` provides serial-core callbacks, and `tegra_tcu_driver` binds the platform device.

## Control Flow
Probe allocates state, prepares mailbox clients, requests the TX channel, initializes the optional console, registers a one-port UART driver, initializes the UART port, adds the port, then requests the RX channel after the port is ready for immediate callbacks. TX drains the xmit FIFO by taking linear FIFO chunks, packing bytes into mailbox words, inserting CR before LF, sending each word, and flushing the TX mailbox. RX mailbox callbacks decode the byte count and bytes from the message word, insert them into the tty flip buffer, and push it. Remove unregisters the console, frees mailbox channels, removes the UART port, and unregisters the driver.

## Dependencies
The file depends on Linux mailbox framework, serial core, tty flip buffers, platform devices, devicetree matching, console infrastructure, and dynamic memory management.

## Integration Points
The driver binds `nvidia,tegra194-tcu`, exposes `ttyTCU`, and uses mailbox channels named `tx` and `rx`. With `CONFIG_SERIAL_TEGRA_TCU_CONSOLE`, it registers a console named `ttyTCU` with `CON_ANYTIME` and writes directly through the mailbox transport.

## Risks
The port has no physical modem control or termios programming, so callers expecting conventional UART control signals get stub behavior. TX is synchronous because every mailbox word is flushed with a timeout, which can be expensive or stall if firmware is slow. RX callbacks assume `tcu->port.state` is valid after the RX channel is requested; requesting RX earlier would be unsafe. Packing supports only three bytes per mailbox word because the top bits store count metadata.

## Test and Build Signals
Build signals include Tegra TCU serial support, mailbox framework availability, and optional console support. Runtime signals include `ttyTCU0` creation, successful `tx` and `rx` mailbox acquisition, console output with CRLF conversion, RX callback delivery into tty buffers, and clean failure unwinding when mailbox or UART registration fails.
