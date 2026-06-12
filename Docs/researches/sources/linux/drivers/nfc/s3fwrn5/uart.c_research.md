# Research: sources/linux/drivers/nfc/s3fwrn5/uart.c

## Purpose

This file implements the serdev UART transport for Samsung S3FWRN82 NFC controllers while reusing the S3FWRN5 NCI core.

## Important APIs/Data Structures

- `struct s3fwrn82_uart_phy` embeds common PHY state, the serdev device, and a receive skb accumulator.
- `uart_phy_ops` uses common wake/mode helpers and a UART-specific write callback.
- `s3fwrn82_uart_read` is the serdev receive callback and assembles NCI frames from byte streams.
- `s3fwrn82_uart_driver` binds OF compatible `samsung,s3fwrn82`.

## Control Flow

Probe allocates PHY state and receive buffer, initializes common mode to cold, opens the serdev port, sets baud rate to 115200, disables flow control, obtains `en` and `wake` GPIOs, and calls `s3fwrn5_probe` with UART PHY ops. Writes use `serdev_device_write` with an unbounded scheduling timeout. Receive callback appends incoming bytes to `recv_skb`, waits until the 3-byte NCI header is present, uses byte 2 as payload length, and when the full frame is accumulated passes the skb to `s3fwrn5_recv_frame`; it then clears the accumulator for the next frame. Remove tears down the shared core, closes serdev, and frees any receive skb.

## Dependencies

The file depends on serdev, GPIO descriptors, NFC/NCI framing, sk_buff helpers, netdevice types, and shared S3FWRN5 PHY/core headers.

## Integration Points

It integrates with device tree via `samsung,s3fwrn82`, with the serial device bus through `module_serdev_device_driver`, and with the shared NCI core through `s3fwrn5_probe` and `s3fwrn5_recv_frame`.

## Risks

Receive assembly is NCI-header based and does not handle firmware-mode header lengths, so firmware update support over UART depends on the same frame shape or is not exercised. The receive buffer length is fixed at 258 bytes; corrupted lengths near the limit can stall or overflow assumptions if upstream framing changes. The initial `recv_skb` allocation in probe is replaced by receive-complete clearing, so allocation paths must avoid leaks and null dereferences.

## Test/Build Signals

Build requires `NFC_NCI`, `SERIAL_DEV_BUS`, GPIO support, and the shared S3FWRN5 core. Runtime signals include serdev open success, exact baud-rate setup, GPIO acquisition, NCI device registration, byte-stream receive completion into NCI frames, and clean close/free on remove.
