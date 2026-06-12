# Research: sources/linux/include/uapi/linux/connector.h

## Purpose
This header defines the generic kernel connector message envelope and the registered connector IDs used to route subsystems over netlink.

## Important APIs/Data Structures
Connector IDs are represented by `struct cb_id` with `idx` and `val`. `struct cn_msg` wraps an ID, sequence, acknowledgement value, payload length, flags, and a flexible `data[]` payload. Constants reserve routes for process events, CIFS, w1, v86d, device mapper, DRBD, and Hyper-V services.

## Control Flow
Subsystems send or receive connector netlink messages identified by `(idx, val)`. Consumers use `seq` and `ack` for request/response tracking and parse `data[]` according to the selected subsystem protocol.

## Dependencies
The header depends on Linux fixed-width types.

## Integration Points
It integrates process events, CIFS connector users, w1 communication, device-mapper userspace logging, DRBD, Hyper-V KVP/VSS, and any code constructing connector netlink messages.

## Risks
`idx`/`val` pairs are global ABI allocations and must remain unique. `CONNECTOR_MAX_MSG_SIZE` bounds payloads, and the flexible payload requires exact length validation before subsystem parsing.

## Test/Build Signals
Build signals include connector clients compiling against `struct cn_msg`. Runtime signals include correct message routing by ID, sequence/ack matching, and rejection of oversized or malformed payloads.
