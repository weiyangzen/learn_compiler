# Research: sources/linux/net/mpls/mpls_gso.c

## Purpose

`mpls_gso.c` adds Generic Segmentation Offload support for MPLS unicast and multicast Ethernet protocols. It temporarily exposes the inner packet to the generic skb GSO engine, then restores MPLS and link-layer headers on each produced segment.

## Important APIs/Data Structures

- `mpls_gso_segment()` is the packet offload callback for MPLS GSO segmentation.
- `mpls_uc_offload` and `mpls_mc_offload` register callbacks for `ETH_P_MPLS_UC` and `ETH_P_MPLS_MC`.
- `dev_add_offload()` and `dev_remove_offload()` bind and unbind the packet offload records.

## Control Flow

The segmenter requires an inner network header, computes the MPLS header length from network to inner-network offsets, rejects non-MPLS-aligned stacks, and pulls the MPLS labels. It switches `skb->protocol` to the inner protocol, clears MAC metadata, and invokes `skb_mac_gso_segment()` using the intersection of device `mpls_features` and requested features. On failure it unwinds with `skb_gso_error_unwind()`. On success it walks all returned segments, restores the original MPLS protocol, pushes MAC plus MPLS header length, resets MAC/network/inner headers, and returns the segment list.

## Dependencies

This file depends on skb header offset invariants, `net/gso.h`, `net/mpls.h`, device `mpls_features`, and the packet offload framework. It assumes the encapsulating path has set inner protocol/header metadata before GSO.

## Integration Points

`mpls_iptunnel.c` advertises a module soft dependency on `mpls_gso`, and MPLS forwarding/tunnel transmit paths rely on GSO validation preserving large packets when the output device supports the required features. Network devices expose MPLS segmentation capability via `mpls_features`.

## Risks

Bad inner header metadata or malformed MPLS header length causes `-EINVAL`. Header restoration must preserve original MAC offsets and lengths for every segment. Feature masking can disable offload unexpectedly when a device does not advertise MPLS-capable inner segmentation. The code only validates MPLS header size alignment, not semantic label contents.

## Test/Build Signals

Build as the MPLS GSO module and verify init logs and packet offload registration. Runtime signals include large TCP/UDP traffic over MPLS LWT or MPLS devices producing valid segmented packets, fallback errors for missing inner headers, and no header corruption in packet captures after segmentation.
