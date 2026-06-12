# Research: sources/linux/include/linux/netfilter/nf_conntrack_tcp.h

## Purpose
Defines TCP-specific conntrack tracking state for sequence/window validation, retransmission detection, and protocol state progression.

## Important APIs/Data Structures
`ip_ct_tcp_state` stores per-direction end sequence, max acknowledged/end positions, maximum window, scale factor, and direction flags. `ip_ct_tcp` contains two directional states, the current `tcp_conntrack` state byte, last packet direction/index, retransmission count, and last sequence/ack/end/window plus SYN window-scale/flags.

## Control Flow
TCP conntrack updates this state for every packet to decide whether a packet is valid for the connection state, whether it is retransmitted or stale, and how timeouts should change. This header only defines the in-conntrack storage.

## Dependencies
Includes UAPI TCP conntrack state definitions and uses conntrack direction constants.

## Integration Points
Used by the TCP protocol tracker and by code that reports conntrack protocol state to userspace.

## Risks
Sequence arithmetic, window scaling, and out-of-sync SYN handling are subtle; incorrect field updates can drop valid traffic or accept invalid refreshes. Directional `seen[2]` indexing must stay aligned with conntrack tuple direction.

## Test/Build Signals
Builds with TCP conntrack, which is core netfilter functionality. Tests should cover handshake, teardown, retransmits, window scaling, out-of-order packets, simultaneous open, and stale packet rejection.
