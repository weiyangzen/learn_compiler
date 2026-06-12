# Research: sources/linux/include/uapi/linux/can/isotp.h

## Purpose
This header defines the SocketCAN ISO 15765-2 transport protocol socket options. It configures segmentation/reassembly behavior, flow-control parameters, transmit and receive timing, padding, addressing, and link-layer CAN/CAN FD choices.

## Important APIs/data structures
`SOL_CAN_ISOTP` is the protocol-level option base. Option names include `CAN_ISOTP_OPTS`, `CAN_ISOTP_RECV_FC`, `CAN_ISOTP_TX_STMIN`, `CAN_ISOTP_RX_STMIN`, and `CAN_ISOTP_LL_OPTS`. `struct can_isotp_options` carries behavior flags, frame transmit time, extended address, padding bytes, and RX extended address. `struct can_isotp_fc_options` carries block size, STmin, and wait-frame maximum. `struct can_isotp_ll_options` selects MTU, transmit data length, and CAN FD flags. Behavior flags cover listen mode, extended addressing, padding, pad validation, half-duplex, forced STmin, wait-for-TX-done, broadcast modes, and dynamic flow control.

## Control flow
Applications bind an ISO-TP CAN socket with RX/TX IDs, set socket options, and then read/write payload streams. The kernel fragments writes into CAN frames, processes flow-control frames, enforces STmin and block size, and reassembles received consecutive frames.

## Dependencies
It includes `linux/types.h` and `linux/can.h` for base CAN constants such as `CAN_MTU`, `CANFD_MTU`, and data length limits.

## Integration points
Diagnostic protocols such as UDS use this ABI over SocketCAN. The header integrates with the base `sockaddr_can.tp` address fields and CAN FD frame flags.

## Risks
Timing values use mixed encodings: STmin in flow-control format and forced STmin in nanoseconds. Padding checks can reject frames from nonconforming ECUs. Broadcast modes intentionally relax normal flow-control behavior and must be used only for suitable addressing.

## Test/build signals
Runtime tests should cover single-frame, multi-frame, flow-control, timeout, padding, extended addressing, CAN FD link-layer settings, and forced STmin behavior on vcan pairs. Build checks should compile diagnostic tools using all option structures.
