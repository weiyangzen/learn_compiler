# Research: sources/linux/include/net/netfilter/ipv6/nf_reject.h

## Purpose
This header declares IPv6 netfilter reject helpers for ICMPv6 unreachable and TCP reset responses.

## Important APIs and Data Structures
APIs include `nf_send_unreach6()`, `nf_send_reset6()`, `nf_reject_skb_v6_tcp_reset()`, and `nf_reject_skb_v6_unreach()`.

## Control Flow
Reject actions inspect an incoming skb and generate either an ICMPv6 error or TCP reset in the same namespace/hook context, optionally returning a prepared skb for emission.

## Dependencies
It depends on IPv6, TCP, sockets, sk_buffs, net namespaces, and hook numbers.

## Integration Points
It integrates netfilter reject targets with IPv6 error and reset generation.

## Risks
ICMPv6 rules about when errors may be sent are strict; helpers must avoid responding to inappropriate packets and must build checksums/routes correctly.

## Test and Build Signals
Build signals are IPv6 netfilter reject modules. Runtime signals include valid ICMPv6 unreachable/TCP reset responses and absence of response loops.
