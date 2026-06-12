# Research: sources/linux/net/ipv4/netfilter/nf_socket_ipv4.c

## Purpose
This file implements slow-path IPv4 socket lookup support for Netfilter socket matching and transparent proxy features. It maps TCP, UDP, and ICMP error packets back to local sockets, including correction for SNATted reply traffic when conntrack is enabled.

## Important APIs and data structures
- `nf_sk_lookup_slow_v4()` is the exported lookup entry point.
- `extract_icmp4_fields()` extracts the quoted inner TCP/UDP tuple from ICMP error payloads.
- `nf_socket_get_sock_v4()` dispatches tuple lookup to `inet_lookup()` for TCP and `udp4_lib_lookup()` for UDP.
- Optional conntrack state is read through `nf_ct_get()` and `IP_CT_ESTABLISHED_REPLY` / `IP_CT_RELATED_REPLY`.

## Control flow
`nf_sk_lookup_slow_v4()` rejects non-first fragments, then extracts a tuple from direct TCP/UDP headers or from the quoted inner packet in ICMP errors. For TCP it computes the data offset needed by the lookup routine. If conntrack says the packet is a reply to an SNATted connection, it restores the original destination address and port before lookup. The final lookup searches the local TCP or UDP socket tables for the adjusted tuple and input interface.

## Dependencies
The file depends on skb header-safe access, TCP/UDP/ICMP header definitions, core socket lookup APIs, inet socket fields, and optional conntrack/NAT status bits.

## Integration points
The exported symbol `nf_sk_lookup_slow_v4()` is used by Netfilter socket expression/match code and transparent proxy logic when a cached or fast lookup is unavailable.

## Risks
ICMP extraction trusts only bounded `skb_header_pointer()` reads, but it handles only ICMP errors quoting TCP or UDP. Fragmented packets are intentionally ignored. Conntrack tuple correction is specific to SNAT reply direction; mistakes here can make socket matches fail or match the post-NAT tuple rather than the owning local socket.

## Test and build signals
Build coverage requires IPv4 Netfilter socket support, with optional conntrack branches compiled when configured. Runtime checks should include TCP and UDP socket matches, ICMP error matching back to sockets, SNAT reply lookup, fragments returning no socket, and proper reference behavior from the underlying TCP/UDP lookup routines.
