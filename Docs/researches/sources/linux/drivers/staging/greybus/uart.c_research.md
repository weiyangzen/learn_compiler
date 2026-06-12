# Research: sources/linux/drivers/staging/greybus/uart.c

## Purpose
This file implements a Greybus UART-to-TTY bridge. It exposes a remote Greybus UART module as Linux `ttyGB*` serial devices, handling receive data, transmit buffering, line coding, modem control, flow control, and disconnect cleanup.

## Important APIs/Data Structures
The main state is `struct gb_tty`, containing the gbphy device, `tty_port`, Greybus connection, minor number, RX/TX locks, line coding, control-line state, TX work item, write FIFO, firmware credits, and completion for drain on close. Key APIs are `tty_alloc_driver()`, `tty_port_register_device()`, `kfifo`, Greybus UART operation types, and `tty_operations`/`tty_port_operations`.

## Control Flow
Module init registers the TTY driver and gbphy driver. Probe creates a Greybus connection with `gb_uart_request_handler()`, allocates a `gb_tty`, initializes FIFO/port/minor state, sends initial control and 9600n81 line coding, enables RX, then registers the tty device. Writes enter the FIFO and are drained by `gb_uart_tx_write_work()` as firmware credits permit. Unsolicited Greybus requests feed RX data into the TTY flip buffer, update serial state, or add credits and wake TX.

## Dependencies
The file depends on Greybus, gbphy runtime PM, Linux TTY core, IDR, kfifo, workqueues, completions, wait queues, capabilities checks, and serial ioctl definitions.

## Integration Points
It integrates with userspace through `/dev/ttyGB*`, with Greybus through UART protocol operations, and with runtime PM through tty port activate/shutdown callbacks. Device matching uses `GBPHY_PROTOCOL(GREYBUS_PROTOCOL_UART)`.

## Risks
Credit accounting is central: over-credit is rejected, and close waits for credits to return after flushing. Serial-state events update `ctrlin` but do not update all `iocount` fields, so modem wait behavior may be limited. Disconnect must coordinate TTY hangup, RX disable, work cancellation, and minor release.

## Test/Build Signals
Build signals are TTY and Greybus symbols resolving and module registration success. Runtime signals include creation of `ttyGB` devices, successful initial line coding/control operations, RX data appearing in a terminal, TX draining as credits arrive, and clean hangup/removal behavior.
