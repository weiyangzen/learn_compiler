# Research: sources/linux/include/uapi/linux/can.h

## Purpose
This is the base SocketCAN UAPI header. It defines CAN identifiers, Classical CAN, CAN FD, and CAN XL frame layouts, MTU sizes, protocol numbers, CAN socket addressing, and CAN ID filters.

## Important APIs/data structures
Important types are `canid_t` and `can_err_mask_t`. Frame structures are `struct can_frame`, `struct canfd_frame`, and `struct canxl_frame`, with flag constants such as `CAN_EFF_FLAG`, `CAN_RTR_FLAG`, `CAN_ERR_FLAG`, `CANFD_BRS`, `CANFD_ESI`, `CANFD_FDF`, `CANXL_XLF`, `CANXL_SEC`, and `CANXL_RRS`. `struct sockaddr_can` carries `AF_CAN`, interface index, and protocol-specific TP/J1939 address unions. `struct can_filter` defines mask-based receive filters with optional `CAN_INV_FILTER`.

## Control flow
Applications create PF_CAN sockets, bind using `sockaddr_can`, send or receive one of the frame structures, and optionally configure filtering. Filter matching follows `(received_can_id & mask) == (can_id & mask)`.

## Dependencies
It includes `linux/types.h`, `linux/socket.h`, and `linux/stddef.h` for fixed-width types, socket family type, and `offsetof`.

## Integration points
All SocketCAN protocol headers build on this file, including raw, BCM, ISO-TP, J1939, gateway, and netlink control. Network drivers and user tools use the same frame layouts and MTU constants.

## Risks
Classical, FD, and XL frames intentionally overlap some header fields, so applications must track MTU/frame type correctly. CAN XL requires `CANXL_XLF` to be set and has much larger payloads. Misconfigured filters can accidentally subscribe to error frames or invert matching.

## Test/build signals
Build signals include compiling SocketCAN tools against all frame structures. Runtime tests should send and receive Classical/FD/XL frames on virtual CAN devices, validate MTU sizing, and verify filter and error-frame matching behavior.
