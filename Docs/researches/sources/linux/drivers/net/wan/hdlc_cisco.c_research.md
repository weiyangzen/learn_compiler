# Research: sources/linux/drivers/net/wan/hdlc_cisco.c

## Purpose
`hdlc_cisco.c` implements Cisco HDLC protocol support on top of the generic HDLC core. It handles Cisco HDLC headers, IP/IPX/IPv6 payload type translation, Cisco keepalive exchanges, peer uptime reporting, and protocol selection through WAN ioctls.

## Important APIs/data structures
`struct hdlc_header` contains the Cisco address, control, and protocol fields. `struct cisco_packet` models keepalive/address control packets. `struct cisco_state` stores `cisco_proto` settings, timer, device pointer, spinlock, last poll timestamp, link-up flag, and TX/RX sequence numbers. The registered `struct hdlc_proto` supplies `start`, `stop`, `type_trans`, `ioctl`, and `netif_rx`; `cisco_header_ops` supplies `create`.

## Control flow
`cisco_ioctl()` handles `IF_PROTO_CISCO` configuration: it validates privileges, line-down state, keepalive interval/timeout, attaches the HDLC line with NRZ and CRC16, allocates `struct cisco_state`, installs header ops, changes the ARP type to `ARPHRD_CISCO`, and marks the device dormant. `cisco_start()` initializes sequence state and starts a timer. The timer sends keepalive requests, marks the link down if no peer acknowledgement arrives before timeout, and reschedules itself. `cisco_rx()` validates Cisco HDLC headers, answers address requests using the device IPv4 address, and updates sequence/ack state for keepalives.

## Dependencies
The file depends on the generic HDLC core, netdevice header operations, skb allocation/transmission, timers, spinlocks, IPv4 in-device RCU traversal, and user-copy helpers.

## Integration points
It registers a `struct hdlc_proto` at module init and is selected through `hdlc_ioctl()`. It sends control packets with `dev_queue_xmit()` and reports payload protocol via `type_trans` for upper network layers. Link status is represented through `netif_dormant_on/off`.

## Risks
Keepalive correctness depends on peer sequence semantics and timer scheduling. The code drops unsupported protocols after logging, so non-IP payload expectations need explicit review. Address replies use the first matching IPv4 address label under RCU and assume the mask handling is acceptable. Timer callbacks use `dev` stored in state and must be stopped synchronously on protocol stop.

## Test/build signals
Build signals are successful module registration and references to Cisco HDLC ioctl types. Runtime signals include `sethdlc` Cisco configuration, generated Cisco headers, keepalive request/reply traffic, dormant-state transitions, and logs for link up/down or invalid control packet lengths.
