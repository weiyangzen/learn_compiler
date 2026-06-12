# Research: sources/linux/include/net/ip6_checksum.h

## Purpose
Declares and defines IPv6 pseudo-header checksum helpers for TCP, UDP, GSO, and skb checksum preparation.

## Important APIs/Data Structures
`csum_ipv6_magic()` computes an IPv6 pseudo-header checksum unless supplied by architecture code. `ip6_compute_pseudo()` returns the complemented pseudo checksum for an skb. `tcp_v6_check()`, `__tcp_v6_send_check()`, `tcp_v6_gso_csum_prep()`, `udp_v6_check()`, and `udp6_set_csum()` support TCP/UDP checksum setup.

## Control Flow
TCP transmit calls `__tcp_v6_send_check()` to seed the TCP checksum field, set checksum start, and offset for hardware completion. GSO preparation clears IPv6 payload length and seeds TCP checksum for segmentation. UDP transmit calls `udp6_set_csum()` or `udp_v6_check()` depending on checksum mode.

## Dependencies
Depends on low-level checksum/byteorder types, `net/ip.h`, IPv6 and TCP headers, skb helpers, and architecture checksum support.

## Integration Points
Used by IPv6 TCP/UDP transmit, GSO segmentation, GRO pseudo-header computation through related helpers, and architectures with or without custom IPv6 checksum implementations.

## Risks
IPv6 UDP checksums are generally mandatory unless explicit no-check behavior is supported by the caller. GSO checksum preparation mutates payload length and TCP check fields for segmentation. Pseudo-header length must match the payload being checksummed.

## Test/Build Signals
Signals include IPv6 TCP/UDP checksum correctness, hardware checksum offload metadata, GSO segmentation checksums, architecture fallback builds, and UDP no-check mode behavior.
