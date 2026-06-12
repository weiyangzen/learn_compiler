# Research: sources/linux/include/net/netfilter/ipv4/nf_reject.h

## Purpose
This header declares IPv4 netfilter reject helpers for ICMP unreachable and TCP reset responses.

## Important APIs and Data Structures
APIs include `nf_send_unreach()`, `nf_send_reset()`, `nf_reject_skb_v4_unreach()`, and `nf_reject_skb_v4_tcp_reset()`.

## Control Flow
Reject targets either send a response directly for an incoming skb or build a reject skb for later emission. ICMP unreachable uses reject codes, while TCP reset builds a reset response with hook and routing context.

## Dependencies
It depends on IPv4, TCP, sockets, sk_buffs, net namespaces, and hook numbers.

## Integration Points
It integrates netfilter reject actions with IPv4 ICMP/TCP response generation.

## Risks
Responses must not be generated for invalid contexts, non-initial fragments, or packets where a reset would be unsafe. Route and hook context must match the original packet.

## Test and Build Signals
Build signals are IPv4 netfilter reject modules. Runtime signals include correct ICMP unreachable/TCP reset packets and no reject loops.
