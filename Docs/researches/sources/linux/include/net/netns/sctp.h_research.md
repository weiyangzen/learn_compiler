# Research: sources/linux/include/net/netns/sctp.h

## Purpose
Defines SCTP per-network-namespace statistics, control sockets, UDP tunneling sockets/ports, address lists, timers, locks, and protocol sysctl policy.

## Important APIs/Data Structures
`struct netns_sctp` includes SNMP stats, optional proc/sysctl headers, control socket, UDP tunneling sockets and ports, local address and wait lists, timers, locks, and many SCTP protocol parameters such as RTO, burst, cookie, SACK, heartbeat, retransmit, PF, accounting, ADDIP, PR-SCTP, auth, interleave, ECN, scope, receive-window update, autoclose, and optional l3mdev accept.

## Control Flow
Namespace initialization creates the control socket, stats, lists, locks, timers, and default sysctls. Address events update the local address list and wait queues. SCTP packet/association code reads the per-net parameters and uses control or UDP tunnel sockets for protocol operations.

## Dependencies
Depends on timers, SNMP stats, sockets, procfs, sysctl, SCTP MIB, list/spinlock infrastructure, and optional L3 master device support.

## Integration Points
Embedded in `struct net` for SCTP protocol stack behavior and observability.

## Risks
Many sysctls directly affect protocol timers and retransmission behavior. Address lists use separate locks for writers and wait queues. UDP tunnel sockets and ports must be kept consistent for encapsulation.

## Test/Build Signals
Runtime signals include SCTP stats movement, control socket responses to OOTB packets, UDP tunneling behavior, sysctl changes affecting associations, and clean timer/list teardown.
