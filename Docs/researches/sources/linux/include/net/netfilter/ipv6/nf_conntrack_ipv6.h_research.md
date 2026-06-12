# Research: sources/linux/include/net/netfilter/ipv6/nf_conntrack_ipv6.h

## Purpose
This header exposes the IPv6 ICMPv6 conntrack layer-4 protocol descriptor.

## Important APIs and Data Structures
It declares `nf_conntrack_l4proto_icmpv6`.

## Control Flow
IPv6 conntrack registration uses the descriptor to parse ICMPv6 tuples and process ICMPv6 error/control traffic.

## Dependencies
It depends on `nf_conntrack_l4proto.h`.

## Integration Points
The integration point is IPv6 conntrack protocol dispatch for ICMPv6.

## Risks
Descriptor declaration and implementation must remain in sync across IPv6 conntrack builds.

## Test and Build Signals
Build signal is IPv6 conntrack compilation. Runtime signal is ICMPv6 packets tracked by the correct L4 handler.
