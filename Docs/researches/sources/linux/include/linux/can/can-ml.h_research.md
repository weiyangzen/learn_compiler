# Research: sources/linux/include/linux/can/can-ml.h

## Purpose
Defines CAN network-layer private data, receive filter lists, and capability bits for Classical CAN, CAN FD, CAN XL, and read-only operation.

## Important APIs/Data Structures
Capability bits include `CAN_CAP_CC`, `CAN_CAP_FD`, `CAN_CAP_XL`, and `CAN_CAP_RO`. `struct can_dev_rcv_lists` stores generic, standard-ID, and extended-ID receive filter lists. `struct can_ml_priv` embeds receive lists, optional J1939 private state, and capability flags.

## Control Flow
Inline helpers get or set CAN ML private data through the netdevice ML private API, test whether a capability is enabled, and assign capability masks.

## Dependencies
Includes CAN, list, and netdevice headers.

## Integration Points
Used by PF_CAN core receive dispatch and CAN protocol modules that need per-device receive lists or capability queries.

## Risks
`can_set_cap()` assumes CAN ML private data has been installed. Capability tests return false when no private data exists, so callers must distinguish absent state if needed.

## Test/Build Signals
Runtime tests should cover receive filter registration, SFF/EFF lookup buckets, capability reporting, and optional J1939 integration.
