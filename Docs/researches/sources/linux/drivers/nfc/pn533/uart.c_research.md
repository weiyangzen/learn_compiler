# Research: sources/linux/drivers/nfc/pn533/uart.c

## Purpose
Implements the PN532 UART transport using the Linux serdev framework. It writes PN533 frames over UART with optional wakeup preamble, parses byte-stream input into whole PN533 frames, retries on command timeout, and registers the common PN533 NFC core.

## Important APIs/data structures
`enum send_wakeup` controls whether to send the PN532 wakeup sequence. `struct pn532_uart_phy` stores the serdev device, receive skb, common PN533 pointer, wakeup state, command timeout timer, and current outgoing buffer. `uart_phy_ops` provides frame send, ACK send, abort, and optional dev up/down callbacks.

## Control flow
Probe allocates PHY/receive buffer, opens serdev, sets baudrate to 115200 with no flow control, initializes timeout timer, creates common PN533 state as `PN533_DEVICE_PN532_AUTOPOLL`, finalizes setup, closes serdev for idle, and registers NFC. `dev_up` opens serdev and sends one last wakeup; `dev_down` closes it and requires wakeup next time. Send optionally writes a fixed wakeup sequence, writes the frame, and arms a short timeout that resends the current frame. Receive appends bytes into an skb until `pn532_uart_rx_is_frame()` finds ACK/error/standard/extended frame boundaries, then calls `pn533_recv_frame()`.

## Dependencies
Uses serdev, timers, skbs, NFC core, OF matching, and PN533 common APIs.

## Integration points
Matches OF compatible `nxp,pn532` and registers a `serdev_device_driver` named `pn532_uart`. Uses common PN533 autopoll support and excludes Type B protocols via `PN533_NO_TYPE_B_PROTOCOLS`.

## Risks
The timeout handler resends `cur_out_buf`, so lifetime assumptions depend on common command completion not freeing the buffer while the timer is active; receive deletes the timer on incoming bytes. The parser scans and pulls to frame start but validity is deferred to common code, so buffer churn under noisy UART input matters. Wakeup state is intentionally not locked and may send extra wakeups.

## Test/build signals
Build requires `SERIAL_DEV_BUS` and PN533 core. Runtime signs include successful serdev open/baud setup, firmware-version setup over UART, parsed RX frames without buffer overflow trimming, and stable operation after idle wakeups.
