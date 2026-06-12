# Research: sources/linux/drivers/net/can/usb/etas_es58x/es58x_fd.h

## Purpose

`es58x_fd.h` defines the ES58X FD wire protocol for ETAS ES582.1 and ES584.1 adapters. It describes command types/IDs, CAN FD controller modes, packed timing/configuration records, packed CAN/CAN FD TX/RX records, echo/event/ack records, and URB command layout and maximum lengths.

## Important APIs/Data Structures

- Channel and bulk constants: `ES582_1_NUM_CAN_CH`, `ES584_1_NUM_CAN_CH`, `ES58X_FD_NUM_CAN_CH`, `ES58X_FD_CHANNEL_IDX_OFFSET`, `ES58X_FD_TX_BULK_MAX`, `ES58X_FD_RX_BULK_MAX`, and `ES58X_FD_ECHO_BULK_MAX`.
- Command enums: `enum es58x_fd_cmd_type`, `enum es58x_fd_can_cmd_id`, and `enum es58x_fd_dev_cmd_id`.
- Controller mode enum: `enum es58x_fd_ctrlmode`.
- Timing/config structures: `struct es58x_fd_bittiming` and `struct es58x_fd_tx_conf_msg`.
- CAN message structures: `struct es58x_fd_tx_can_msg`, `struct es58x_fd_rx_can_msg`, `struct es58x_fd_echo_msg`, `struct es58x_fd_rx_event_msg`, and `struct es58x_fd_tx_ack_msg`.
- Top-level packed command: `struct es58x_fd_urb_cmd`.
- Size macros: `ES58X_FD_CAN_CONF_LEN`, `ES58X_FD_CANFD_CONF_LEN`, `ES58X_FD_CAN_TX_LEN`, `ES58X_FD_CANFD_TX_LEN`, `ES58X_FD_CAN_RX_LEN`, `ES58X_FD_CANFD_RX_LEN`, `ES58X_FD_URB_CMD_HEADER_LEN`, `ES58X_FD_TX_URB_CMD_MAX_LEN`, and `ES58X_FD_RX_URB_CMD_MAX_LEN`.

## Control Flow

The header has no executable code. Runtime flow is driven by the command IDs it defines: `es58x_fd.c` switches on CAN/CANFD command IDs for channel enable/disable, TX, echo, RX, reset returns, and error/event messages, while device command IDs currently handle timestamps. The same TX/RX CAN message layout supports classic and FD frames, with either `dlc` or `len` interpreted based on command type and flags.

## Dependencies

The file includes `<linux/types.h>` and relies on CAN constants such as `CANFD_MAX_DLEN` and `CAN_MAX_DLEN` supplied by the broader ES58X include context. Size macros depend on the common `ES58X_SIZEOF_URB_CMD()` macro after inclusion through `es58x_core.h`.

## Integration Points

- Included by `es58x_core.h` and used in `union es58x_urb_cmd`.
- Consumed by `es58x_fd.c` for encoding and decoding ES582.1/ES584.1 protocol messages.
- Supplies max URB sizes to `es58x_fd_param`, which sizes the common core RX command buffer and TX URB buffers.

## Risks

- All structures are packed firmware ABI; field changes break device compatibility.
- Some lengths are command-mode dependent, so code must use the appropriate classic or FD size macros and sanitize FD lengths.
- Channel numbering is zero-based for FD devices, unlike ES581.4, which requires family-specific offset handling.
- The `packet_idx` field is only `u8`, placing wraparound requirements on echo handling.

## Test/Build Signals

- Compile both `es58x_fd.c` and `es58x_core.c` after any header change to validate macro ordering and structure references.
- Protocol tests should cover exact command lengths for classic CAN config, CAN FD config, TX/RX classic frames, TX/RX FD frames, echo arrays, event messages, TX acks, and timestamp replies.
- Boundary tests should exercise maximum bulk counts and maximum CAN FD payload sizes.
