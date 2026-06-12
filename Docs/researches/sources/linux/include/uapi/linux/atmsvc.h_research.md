# Research: sources/linux/include/uapi/linux/atmsvc.h

## Purpose
`atmsvc.h` defines the kernel-to-atmsigd signaling daemon ABI for ATM switched virtual circuits.

## Important APIs/Data Structures
`ATMSIGD_CTRL` makes a socket the signaling daemon control socket. `enum atmsvc_msg_type` defines bind, connect, accept, reject, listen, okay, error, indicate, close, interface notify, modify, identify, terminate, addparty, and dropparty messages. `struct atmsvc_msg` carries kernel VCC tokens, reply status, PVC/SVC addresses, QoS, SAP, session, and service address. `SELECT_TOP_PCR` chooses a requested PCR from traffic parameters.

## Control Flow
The signaling daemon receives kernel requests, performs ATM signaling decisions, sends okay/error/close or indication messages, and coordinates p2mp party operations and interface notifications.

## Dependencies
The header includes `linux/atmapi.h`, `linux/atm.h`, and `linux/atmioc.h`.

## Integration Points
It integrates the kernel ATM SVC implementation with the user-mode `atmsigd` process and the broader ATM address/QoS/SAP ABI.

## Risks
The daemon and kernel must agree on message semantics and PCR policy. `atm_kptr_t` fields are opaque handles and must not be dereferenced by userspace.

## Test/Build Signals
Signals include atmsigd build coverage, control-socket registration tests, connect/accept/reject/close message round trips, p2mp add/drop tests, and QoS policy tests for `SELECT_TOP_PCR`.
