# Research: sources/linux/drivers/net/can/usb/etas_es58x/es58x_fd.c

## Purpose

`es58x_fd.c` implements the ES58X FD protocol family used by ETAS ES582.1 and ES584.1 CAN FD adapters. It provides protocol-specific URB decoding, CAN/CAN FD TX encoding, channel enable/disable commands, timestamp requests, timing constants, TDC support, and the operator/parameter tables consumed by the common ES58X core.

## Important APIs/Data Structures

- Exported protocol descriptors: `es58x_fd_param` and `es58x_fd_ops`.
- Operator callbacks: `es58x_fd_get_msg_len()`, `es58x_fd_handle_urb_cmd()`, `es58x_fd_fill_urb_header()`, `es58x_fd_tx_can_msg()`, `es58x_fd_enable_channel()`, `es58x_fd_disable_channel()`, and `es58x_fd_get_timestamp()`.
- RX handlers: `es58x_fd_echo_msg()`, `es58x_fd_rx_can_msg()`, `es58x_fd_rx_event_msg()`, `es58x_fd_rx_cmd_ret_u32()`, and `es58x_fd_tx_ack_msg()`.
- `es58x_fd_sizeof_rx_tx_msg()` computes variable wire lengths for classic and FD message payloads.
- Timing objects: `es58x_fd_nom_bittiming_const`, `es58x_fd_data_bittiming_const`, and `es58x_tdc_const`.

## Control Flow

Incoming URB commands are dispatched by `es58x_fd_handle_urb_cmd()`. CAN and CANFD command types are routed to `es58x_fd_can_cmd_id()`, which first maps the zero-based channel index to a netdev, then handles enable/disable returns, TX ack, echo messages, RX messages, reset returns, and error/event messages. Device command type currently handles timestamp replies. Unknown type/id combinations return `-EBADRQC` and are logged.

RX CAN messages are stored as a concatenated variable-length buffer. `es58x_fd_rx_can_msg()` validates maximum buffer size, walks each message using `es58x_fd_sizeof_rx_tx_msg()`, checks payload length, converts device flags and IDs, and calls `es58x_rx_can_msg()` while the netdev is running. Echo messages carry one-byte packet indexes, so `es58x_fd_echo_msg()` reconstructs the full index from `tx_tail` high bits and validates consecutive echoes before completing common echo skbs.

Transmit appends either classic CAN or CAN FD messages to the current bulk URB, selecting command type based on skb type when the URB is first initialized. It stores an eight-bit packet index, raw CAN ID, ES58X flags, DLC or length, and payload, then updates message and URB lengths. Enabling a channel converts nominal timing, optional data timing, listen-only/active mode, CAN FD or non-ISO FD mode, optional automatic TDC parameters, and sends an enable-channel message with a classic-only or FD-sized configuration payload.

## Dependencies

This file depends on the common ES58X core for USB submission, echo FIFO, RX skb creation, timestamp handling, command return handling, and netdevice lookup. It uses `es58x_fd.h` wire formats, unaligned little-endian helpers, SocketCAN CAN FD helpers, and Linux unit constants.

## Integration Points

- `es58x_core.c` selects `es58x_fd_param` and `es58x_fd_ops` when USB `driver_info` includes `ES58X_FD_FAMILY`.
- `es58x_fd_param` exposes CAN FD, non-ISO FD, listen-only, loopback, triple sampling, CC_LEN8_DLC, and automatic TDC capabilities to SocketCAN.
- ES582.1 dual-channel and ES584.1 single-channel differentiation is handled in the common core by USB ID flags; this file supports up to two FD channels.

## Risks

- Packet indexes are only one byte on the wire; reconstruction from `tx_tail` must remain synchronized with common echo FIFO state.
- Variable-length concatenated RX/TX buffers require exact size computation for both classic and FD frames.
- The driver avoids mixing classic and FD frames in one bulk URB; common core must commit before mode changes.
- `reset_device` is unavailable for FD firmware, so critical error recovery cannot rely on a protocol reset.

## Test/Build Signals

- Build should verify CAN FD and TDC symbols are available through SocketCAN headers.
- Runtime tests should cover ES582.1 and ES584.1 probe, classic CAN mode, CAN FD mode with BRS/ESI, non-ISO FD control mode, listen-only, triple sampling, TDC-enabled FD timing, bulk TX, echo wraparound past 255 packet indexes, error/event handling, timestamp calibration, and bus-off restart.
- Length validation paths should be tested with maximum 64-byte FD frames and mixed classic/FD queue transitions.
