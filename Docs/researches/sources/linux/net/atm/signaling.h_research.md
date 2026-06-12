# Research: sources/linux/net/atm/signaling.h

## Purpose
`signaling.h` declares the ATM SVC signaling-daemon interface used by SVC sockets and ioctl attach code.

## Important APIs/Data Structures
It declares the global `sigd`, plus `sigd_enq2`, `sigd_enq`, and `sigd_attach`. The main data types are `struct atm_vcc`, `enum atmsvc_msg_type`, `struct sockaddr_atmpvc`, `struct sockaddr_atmsvc`, and `struct atm_qos`.

## Control Flow
The header does not execute logic, but it documents that `sigd_enq` is a convenience wrapper over `sigd_enq2` for common messages. SVC operations enqueue signaling requests through these declarations, and ioctl attach uses `sigd_attach` to designate the daemon VCC.

## Dependencies
It includes ATM, ATM device, and ATM SVC headers for message and address types.

## Integration Points
`svc.c` uses enqueue functions for bind, connect, listen, accept, close, addparty, dropparty, and QoS modification. `ioctl.c` calls `sigd_attach`. `proc.c` and `svc.c` access `sigd` to detect daemon availability.

## Risks
The global `sigd` is shared state without a rich wrapper API, so users must treat it as daemon liveness only and avoid dereferencing outside established patterns. Signature drift breaks all SVC signaling operations.

## Test/Build Signals
Build signals are clean includes across `signaling.c`, `svc.c`, `ioctl.c`, and `proc.c`. Runtime signals are SVC operations correctly returning `-EUNATCH` when `sigd` is absent and waking after `sigd` replies.
