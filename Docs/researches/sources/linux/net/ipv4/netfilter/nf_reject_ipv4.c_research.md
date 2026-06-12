# Research: sources/linux/net/ipv4/netfilter/nf_reject_ipv4.c

## Purpose
This file provides the IPv4 rejection core used by Netfilter targets and nftables expressions. It constructs and sends TCP reset packets and ICMP destination-unreachable replies in response to rejected IPv4 packets.

## Important APIs and data structures
- `nf_reject_skb_v4_tcp_reset()` allocates and returns a new skb containing a TCP RST response.
- `nf_reject_skb_v4_unreach()` allocates and returns a new skb containing an ICMP destination-unreachable response.
- `nf_send_reset()` sends a TCP RST directly through routing and local output, with bridge-netfilter handling when enabled.
- `nf_send_unreach()` sends an ICMP unreachable through `icmp_send()` after checksum validation.
- Internal helpers validate IPv4 headers, retrieve TCP headers, build IPv4 headers, build TCP reset headers, and attach a destination route when missing.

## Control flow
Incoming packets are first validated by `nf_reject_iphdr_validate()`, which pulls enough data for the IPv4 header, checks version/IHL/total length, and ensures header bytes are available. TCP reset generation rejects fragments, non-TCP packets, RST packets, and packets with bad TCP checksums. It then swaps addresses and ports, derives sequence/acknowledgment numbers, marks checksum as partial, routes the skb if sending immediately, attaches conntrack state, and transmits.

ICMP unreachable generation rejects non-initial fragments and avoids replying to ICMP destination-unreachable packets. It trims the original skb to the IP total length, validates checksum when needed, copies up to the RFC-bounded payload into the ICMP body, computes the ICMP checksum, and either returns the skb or sends via `icmp_send()`.

## Dependencies
The file depends on IPv4 routing, TCP helpers, dst entries, Netfilter IPv4 checksum helpers, conntrack skb attachment, bridge netfilter metadata, and standard ICMP output. It reads the per-network default IPv4 TTL and route hop limit.

## Integration points
`nf_reject_skb_v4_tcp_reset()`, `nf_reject_skb_v4_unreach()`, `nf_send_reset()`, and `nf_send_unreach()` are exported GPL symbols. `nft_reject_ipv4.c` and iptables-style reject targets consume these helpers to implement user-visible reject actions.

## Risks
The code mutates the input skb in the ICMP path through pull and trim operations, so callers must tolerate that. Bridged traffic needs special Ethernet header construction to avoid wrong source MACs. Checksum validation is hook-dependent, and sending a reply to malformed or fragmented packets must remain conservative to avoid amplification or invalid output.

## Test and build signals
Build with IPv4 Netfilter reject support should export the expected symbols. Runtime signals include correct TCP RST generation for non-RST TCP packets, no response to fragments or bad checksums, correct ICMP unreachable payload size and checksum, bridge-netfilter RST delivery when configured, and nftables/iptables reject rules dropping the original packet after reply emission.
