# Research: sources/linux/include/uapi/linux/can/raw.h

## Purpose
This header defines SocketCAN RAW protocol socket options for direct CAN frame send/receive, filtering, loopback behavior, error-frame subscription, and CAN FD/XL frame enablement.

## Important APIs/data structures
`SOL_CAN_RAW` is the protocol option level. Option enum entries include `CAN_RAW_FILTER`, `CAN_RAW_ERR_FILTER`, `CAN_RAW_LOOPBACK`, `CAN_RAW_RECV_OWN_MSGS`, `CAN_RAW_FD_FRAMES`, `CAN_RAW_JOIN_FILTERS`, and `CAN_RAW_XL_FRAMES`. The option payloads are typically arrays of `struct can_filter`, error masks, or integer booleans.

## Control flow
Applications create a raw CAN socket, set options, bind to an interface, and read/write `can_frame`, `canfd_frame`, or `canxl_frame` buffers depending on enabled modes. The kernel filters inbound frames and optionally loops back sent frames.

## Dependencies
It includes `linux/can.h` for base protocol constants, frames, filters, and `SOL_CAN_BASE`.

## Integration points
Raw sockets are the foundational SocketCAN data-plane API used by testing tools, bus monitors, gateways, and protocol implementations that do their own higher-layer framing.

## Risks
FD and XL frames are opt-in, so applications must enable the correct options before sending or receiving larger MTUs. Joining filters changes filter semantics from OR-like matching to intersection-style behavior. Loopback and receive-own settings can surprise applications that assume only bus-originated traffic.

## Test/build signals
Runtime tests should set each socket option on vcan, validate filter matching, error filter delivery, own-message loopback, FD frame transfer, and XL frame enablement. Build checks should compile tools that include both `raw.h` and base CAN headers.
