# Research: sources/linux/include/linux/ip.h

## Purpose
This header provides kernel-side helpers for IPv4 packet header access and total-length handling on `struct sk_buff`. It wraps UAPI IPv4 definitions with skb-aware inline utilities used by networking fast paths.

## Important APIs and Data Structures
The important data structure is the UAPI `struct iphdr`. Helper APIs include `ip_hdr()`, `inner_ip_hdr()`, `ipip_hdr()`, `ip_transport_len()`, `iph_totlen()`, `skb_ip_totlen()`, and `iph_set_totlen()`. `IP_MAX_MTU` documents the 16-bit IPv4 datagram length limit.

## Control Flow
Callers derive IPv4 header pointers from skb network, inner network, or transport offsets. Length helpers convert network byte order `tot_len` and account for GSO TCP packets, where a zero total length can represent a packet larger than the 16-bit field. `iph_set_totlen()` writes zero for lengths beyond `IP_MAX_MTU`.

## Dependencies
The file depends on `linux/skbuff.h`, byte-order helpers such as `ntohs()`/`htons()`, skb GSO predicates, and `uapi/linux/ip.h`.

## Integration Points
It is a low-level include for IPv4 input, output, tunneling, segmentation, and encapsulation code that already has an skb with established header offsets.

## Risks
Mis-set skb header offsets will make these helpers return invalid pointers. Length calculations must preserve the GSO oversized-packet convention or segmentation and checksum paths can disagree.

## Test/Build Signals
Build coverage should include IPv4 and GSO-enabled networking. Tests should exercise normal datagrams, tunneled headers, and oversized TCP GSO frames with `tot_len` encoded as zero.
