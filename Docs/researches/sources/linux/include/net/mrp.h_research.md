# Research: sources/linux/include/net/mrp.h

## Purpose
This header defines Multiple Registration Protocol packet formats and applicant state-machine interfaces used by bridge/VLAN registration protocols.

## Important APIs and Data Structures
Important structures include PDU/message/vector attribute headers, `struct mrp_skb_cb`, `struct mrp_attr`, `struct mrp_application`, `struct mrp_applicant`, and `struct mrp_port`. Enums describe vector events, applicant states, incoming events, transmit actions, and known applications. APIs register/unregister applications, initialize/uninitialize applicants on devices, and request join/leave for attributes.

## Control Flow
An MRP application registers its type, group address, attribute length, and callbacks. Per-port applicants process events through the applicant state machine, emit vector attributes in PDUs, and call join/leave callbacks when declarations change. skb control data records source port and application while frames traverse processing.

## Dependencies
It depends on sk_buffs, netdevices, timers/work for applicant behavior in consumers, endian fields, and bridge/VLAN protocol users.

## Integration Points
MRP is consumed by bridge protocols such as MVRP/MMRP-like registration. It integrates link-layer PDUs with per-port state and application callbacks.

## Risks
State-machine transitions and vector attribute lengths must match the protocol. Incorrect application registration or attr length handling can desynchronize declarations across ports.

## Test and Build Signals
Build signals are bridge/MRP-enabled builds. Runtime signals include application registration, applicant init on ports, join/leave requests producing PDUs, and received PDUs updating declarations.
