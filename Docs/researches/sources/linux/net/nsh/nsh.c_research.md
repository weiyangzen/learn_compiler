# Research: sources/linux/net/nsh/nsh.c

## Purpose
This file implements core NSH packet manipulation helpers and GSO offload support. It exports `nsh_push()` and `nsh_pop()` for encapsulating and decapsulating skbs with Network Service Header, and registers an `ETH_P_NSH` packet offload handler.

## Important APIs and Data Structures
- `nsh_push(struct sk_buff *skb, const struct nshhdr *pushed_nh)` prepends an NSH header, derives and stores the original payload protocol in `nh->np`, updates checksums, and sets skb protocol to `ETH_P_NSH`.
- `nsh_pop(struct sk_buff *skb)` validates and removes the NSH header, maps the NSH next-protocol field back to an Ethernet protocol, and resets skb header pointers.
- `nsh_gso_segment()` temporarily removes NSH encapsulation, segments the inner packet, and restores outer NSH and MAC header layout on each segment.
- `nsh_packet_offload` registers `.gso_segment` for `ETH_P_NSH`.

## Control Flow
Push first decides the next protocol from either `skb->mac_len` or `skb->protocol` through tunnel protocol mapping. It ensures enough writable headroom, copies the supplied NSH header, overwrites the next-protocol field, updates checksum state, and resets MAC/network metadata for the new outer header.

Pop pulls the base header, computes the full NSH length, validates it, converts the next-protocol field back to an Ethernet protocol, pulls the full header with checksum adjustment, resets header metadata, and updates `skb->protocol`.

GSO segmentation validates the NSH length and next protocol, pulls NSH before calling `skb_mac_gso_segment()`, and then pushes the original NSH plus outer header back onto every returned segment.

## Dependencies
The file depends on skb header manipulation, checksum helpers, generic segmentation offload APIs, tunnel protocol conversion (`tun_p_from_eth_p()` and `tun_p_to_eth_p()`), and public NSH definitions from `<net/nsh.h>`.

## Integration Points
Open vSwitch action execution calls `nsh_push()` and `nsh_pop()` for `OVS_ACTION_ATTR_PUSH_NSH` and `OVS_ACTION_ATTR_POP_NSH`. The packet offload registration integrates with the network stack so NSH-encapsulated packets can be segmented correctly.

## Risks
Unsupported inner protocol mappings return `-EAFNOSUPPORT`, which callers must handle as action errors. Header length validation protects against malformed NSH headers, but callers still need enough skb data pulled. GSO handling mutates skb header state temporarily, so unwind correctness matters when segmentation fails.

## Test and Build Signals
Build signals include exported symbols resolving for OVS and successful registration of `nsh_packet_offload`. Runtime tests should cover push/pop round trips for Ethernet and non-Ethernet inner protocols, malformed or too-short NSH headers, unsupported next protocols, and GSO segmentation of NSH-encapsulated traffic.
