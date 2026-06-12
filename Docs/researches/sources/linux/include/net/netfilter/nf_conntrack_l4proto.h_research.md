# Research: sources/linux/include/net/netfilter/nf_conntrack_l4proto.h

## Purpose
This header defines layer-4 protocol handlers for conntrack and common protocol-specific packet/tuple helpers.

## Important APIs and Data Structures
`struct nf_conntrack_l4proto` provides per-protocol callbacks for packet-to-tuple extraction, packet processing, error handling, tuple-to/from-netlink conversion, and nlattr policy. APIs cover ICMP/ICMPv6 tuple extraction/inversion, generic inet error handling, per-protocol packet handlers for ICMP, UDP, TCP, SCTP, GRE, per-net protocol initialization, descriptor lookup, port nlattr conversion, invalid-packet logging, protocol pernet accessors, TCP liberal mode, and TCP established-state checks.

## Control Flow
Conntrack dispatch finds a protocol descriptor by L4 protocol number, extracts tuple fields, handles protocol errors, and calls the packet callback to update state and timeout. Netlink dump/restore paths call tuple nlattr helpers. Per-net init seeds protocol timeout/config structures.

## Dependencies
It depends on conntrack objects/tuples, sk_buffs, netlink attributes, protocol-specific per-net structs, TCP/SCTP/GRE/UDP/ICMP support, and optional invalid logging.

## Integration Points
It integrates conntrack core with each supported transport/control protocol and with ctnetlink tuple serialization.

## Risks
Tuple parsing must validate packet lengths and header offsets. Protocol state machines, especially TCP/SCTP, must handle invalid packets without corrupting conntrack state. Logging stubs must preserve call signatures across configs.

## Test and Build Signals
Build signals include protocol tracker combinations and netlink support. Runtime signals include correct tuple extraction, invalid packet accounting/logging, per-protocol timeouts, and TCP established-state detection.
