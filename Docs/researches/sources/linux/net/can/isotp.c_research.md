# Research: sources/linux/net/can/isotp.c

## Purpose
`isotp.c` implements the PF_CAN ISO 15765-2 transport protocol (`CAN_ISOTP`). It segments and reassembles ISO-TP PDUs over CAN or CAN FD, manages flow control, padding, broadcast modes, timers, and socket options.

## Important APIs/data structures
- `struct isotp_sock` extends `struct sock` with bound interface/CAN IDs, options, timers, wait queue, receive lock, and RX/TX transport contexts.
- `struct tpcon` stores one transport context: buffer, buffer size, PDU length, index, state, block size, sequence number, link-layer length, and default static buffer.
- `isotp_bind()` registers receive filters for data and local echo through `can_rx_register()`.
- `isotp_rcv()` processes incoming ISO-TP data and flow-control frames.
- `isotp_sendmsg()` builds Single Frame or First Frame output, starts timers, and drives multi-frame sends.
- Socket options are handled by `isotp_setsockopt()`/`isotp_getsockopt()` for protocol, flow-control, STmin, and link-layer settings.

## Control flow
Module init clamps `max_pdu_size`, registers `CAN_ISOTP`, and installs a netdevice notifier. Socket init loads default ISO-TP options, initializes state machines and timers, and attaches notifier state.

Binding validates CAN IDs and device MTU, then registers the configured RX ID for inbound frames unless broadcast mode suppresses flow-control reception, plus the TX ID for echo handling. Receive flow decodes N_PCI type, validates padding and extended addressing, accepts single frames directly, initializes multi-frame receive on first frames, sends flow-control frames when needed, and assembles consecutive frames until a complete PDU is queued to the socket. Send flow serializes one PDU at a time, chooses single-frame or multi-frame mode, waits for flow-control or echo as required, and schedules consecutive frame timers.

## Dependencies
This file depends on PF_CAN core helpers, CAN skb extensions, CAN ISO-TP uapi structures, hrtimers, wait queues, netdevice lookup/notifiers, and datagram socket queues.

## Integration points
It registers as `CAN_ISOTP` `SOCK_DGRAM` through `can_proto_register()`. It uses PF_CAN receive filters for both peer frames and local echo frames, `can_send()` for all protocol frames, and netdevice notifications to unregister filters and report `ENODEV` or `ENETDOWN`.

## Risks
The TX state machine intentionally serializes writes; interrupt paths must reset timers and wake waiters consistently. Padding, extended address, CAN FD DLC, and broadcast-mode combinations are easy to misconfigure. Dynamic allocation of buffers above the default size changes teardown requirements. Filter registration errors are not deeply elaborated in bind flow, so tests should cover partial registration and device removal.

## Test/build signals
Build signals include `CAN_ISOTP` registration and notifier registration. Runtime signals include bind validation against CAN/CAN FD MTU, successful single-frame round trips, multi-frame flow-control exchange, echo timeout behavior, socket option get/set behavior before bind, and cleanup on release or netdevice unregister.
