# Research: sources/linux/drivers/net/can/usb/etas_es58x/es58x_core.h

## Purpose

`es58x_core.h` is the shared contract for the ETAS ES58X driver family. It defines common enums, flags, return codes, device/channel structures, parameter/operator interfaces, size and validation helpers, CAN ID/flag conversion helpers, and cross-file declarations used by `es58x_core.c`, `es581_4.c`, `es58x_fd.c`, and `es58x_devlink.c`.

## Important APIs/Data Structures

- Common limits: `ES58X_RX_URBS_MAX`, `ES58X_TX_URBS_MAX`, `ES58X_TX_BULK_MAX`, `ES58X_RX_BULK_MAX`, `ES58X_ECHO_BULK_MAX`, and `ES58X_NUM_CAN_CH_MAX`.
- Shared enums: `es58x_driver_info`, `es58x_echo`, physical-layer/sample/sync enums, `es58x_flag`, `es58x_err`, `es58x_event`, `es58x_ret_u8`, `es58x_ret_u32`, and `es58x_ret_type`.
- `union es58x_urb_cmd` overlays ES581.4 and ES58X FD URB commands and exposes common SOF/type/id/raw command fields.
- `struct es58x_priv` is per-channel state embedded behind a CAN netdevice.
- `struct es58x_parameters` captures hardware-variant constants used by the core for timing, supported modes, SOF values, max URB lengths, FIFO sizing, DQL, and URB counts.
- `struct es58x_operators` is the protocol-specific method table.
- `struct es58x_device` is per-USB-device state and contains USB pipes/anchors, netdev array, devlink-private version information, timestamp state, channel counts, and a flexible RX command buffer.
- Helper macros/functions: `es58x_check_msg_len`, `es58x_check_msg_max_len`, `es58x_msg_num_element`, `ES58X_SIZEOF_URB_CMD`, `es58x_get_urb_cmd_len`, `es58x_get_netdev`, `es58x_get_raw_can_id`, and `es58x_get_flags`.

## Control Flow

The header has no standalone runtime path, but it defines the control contracts used by the common core. The core calls methods in `struct es58x_operators` for message length extraction, URB dispatch, header filling, TX message append, channel enable/disable, optional reset, and timestamp request. Protocol files call exported core helpers declared here to deliver RX frames, report errors/events, complete echoes, process command returns, and send control messages.

## Dependencies

The header includes Linux CAN, CAN device, netdevice, USB, type, and devlink headers. It includes both protocol headers (`es581_4.h` and `es58x_fd.h`) to build the common URB union and max-size macros. It declares symbols implemented in all ETAS driver compilation units.

## Integration Points

- Central ABI boundary between common and protocol-specific ETAS code.
- Exposes devlink integration through `es58x_parse_product_info()` and `es58x_dl_ops`.
- Carries CAN netdevice state and devlink port state together in `struct es58x_priv`.
- Encodes device-family quirks via `enum es58x_driver_info` and `struct es58x_parameters`.

## Risks

- `struct can_priv` must remain the first member of `struct es58x_priv`; SocketCAN assumptions depend on it.
- Validation macros rely on array-vs-pointer behavior and compile-time object sizes; misuse with pointers can produce wrong checks.
- Packed protocol structures in the included headers require unaligned access in implementation files.
- The flexible `rx_cmd_buf` sizing depends on `es58x_sizeof_es58x_device()` and the selected parameter table; wrong max lengths can overflow or truncate split URB reconstruction.

## Test/Build Signals

- Header changes should be built with both protocol families enabled because `union es58x_urb_cmd` and max macros touch both.
- Static build checks should verify no include-cycle or macro-order regression around `ES58X_SIZEOF_URB_CMD`.
- Runtime validation should indirectly cover this header through RX length checks, channel lookup, CAN flag conversion, echo FIFO sizing, and CAN FD/classic mode capability exposure.
