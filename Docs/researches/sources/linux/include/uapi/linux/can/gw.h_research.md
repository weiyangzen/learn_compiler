# Research: sources/linux/include/uapi/linux/can/gw.h

## Purpose
This header defines the rtnetlink ABI for SocketCAN gateway/router/bridge rules. It describes rule messages, attributes, frame modification operations, checksum generation, and routing flags.

## Important APIs/data structures
`struct rtcanmsg` carries CAN family, gateway type, and flags. Gateway types currently include CAN-to-CAN routing. Attribute enums cover frame modifications, checksum operations, counters, source/destination interfaces, filters, hop limits, modification IDs, and CAN FD modifications. `struct cgw_frame_mod` and `struct cgw_fdframe_mod` carry replacement/mask frames plus a modification type. `struct cgw_csum_xor` and `struct cgw_csum_crc8` define checksum insertion parameters, including CRC table and profiles.

## Control flow
User space sends rtnetlink messages with `rtcanmsg` and attributes. The kernel installs or updates gateway rules that match source interfaces/filters, optionally modify frames, compute checksums, enforce hop limits, and transmit to destination interfaces.

## Dependencies
It includes `linux/types.h` and `linux/can.h`.

## Integration points
The header integrates with `iproute2` CAN gateway support and CAN networking internals. It bridges netlink configuration with CAN frame forwarding paths and supports both Classical CAN and CAN FD.

## Risks
Checksum and modification attributes operate on frame bytes and indices; invalid index ranges or mismatched frame type can cause rule rejection or incorrect payloads. Gateway loops are controlled through hop limits and flags, so misconfiguration can amplify traffic. Packed structs require exact netlink attribute lengths.

## Test/build signals
Runtime tests should install CAN gateway rules between vcan interfaces, validate ID/data/DLC modifications, confirm counters, and exercise XOR/CRC8 checksum insertion. Build tests should verify netlink attribute lengths match the struct size macros.
