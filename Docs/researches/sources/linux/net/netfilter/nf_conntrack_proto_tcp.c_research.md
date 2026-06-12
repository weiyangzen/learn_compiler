# Research: sources/linux/net/netfilter/nf_conntrack_proto_tcp.c

## Purpose
This file implements TCP conntrack state tracking. It validates TCP packets, models connection state transitions, tracks sequence/window state including SACK and NAT sequence offsets, handles loose pickup and challenge-ACK cases, adjusts timeouts for retransmission/unacked data, and exposes TCP protocol info through procfs/netlink/cttimeout.

## Important APIs/Data Structures
- `tcp_conntracks[2][6][TCP_CONNTRACK_MAX]` maps direction, flag class, and old state to a new state.
- `struct ip_ct_tcp_state` records per-direction sequence end, max end, max window, max ack, window scale, and flags.
- `tcp_options()` parses SACK-permitted and window-scale options.
- `tcp_in_window()` performs sequence, ACK, SACK, and receive-window validation.
- `nf_conntrack_tcp_packet()` is the main state machine and timeout selection path.
- `nf_conntrack_tcp_set_closing()` externally forces confirmed flows to close state.
- `tcp_to_nlattr()` and `nlattr_to_tcp()` serialize/restore TCP state, flags, and window scales.

## Control Flow
Packet handling reads and validates the TCP header, checksum, and flag combination. Unconfirmed conntracks are initialized by `tcp_new()`, either from an initial SYN or loose midstream pickup when `tcp_loose` is enabled. Under `ct->lock`, the transition table classifies the packet, with special cases for TIME_WAIT reopen, ignored SYN/SYN-ACK resynchronization, SYN proxy keepalive, simultaneous open, challenge ACKs, and suspicious RSTs.

Valid candidates pass through `tcp_in_window()`, which accounts for NAT sequence offsets, SACK blocks, window scaling, retransmission detection, and lower/upper sequence and ACK bounds. Accepted packets update state, choose shortened or state-specific timeouts, set `IPS_ASSURED` after a valid established reply, and refresh accounting.

## Dependencies
Dependencies include TCP/IP headers, checksum helpers, conntrack core, event cache, seqadj offsets, synproxy state, timeout support, logging, and optional flowtable/procfs/netlink/cttimeout support.

## Integration Points
`nf_conntrack_proto.c` dispatches TCP here and resets TCP max-window tracking when hooks are enabled for an existing namespace. Helpers and NAT use sequence adjustment state that this file consults through `nf_ct_seq_offset()`. Standalone sysctl maps TCP timeouts and liberal/loose/RST/retrans knobs to per-net state.

## Risks
TCP validation is high-risk because accepting too much can misclassify flows and rejecting too much can break real networks. Loose pickup deliberately marks both directions SACK-permitted/liberal. Invalid FIN/RST handling can lower established timeouts. Sequence adjustment and SACK parsing must stay synchronized with NAT payload mangling.

## Test/Build Signals
Regression coverage should include normal handshake/close, simultaneous open, retransmitted SYNs, midstream pickup with loose on/off, out-of-window data, invalid RST options, challenge ACKs, SACK with NAT seq offsets, zero-window and retransmission timeouts, netlink restore, and sysctl timeout updates.
