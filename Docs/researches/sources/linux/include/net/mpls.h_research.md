# Research: sources/linux/include/net/mpls.h

## Purpose
This header provides minimal MPLS shim-header helpers for packet paths that need to recognize and encode MPLS labels.

## Important APIs and Data Structures
It defines `MPLS_HLEN`, `struct mpls_shim_hdr`, `eth_p_mpls()` for MPLS unicast/multicast EtherTypes, `mpls_hdr()` to access the skb network header as an MPLS shim, and `mpls_entry_encode()` to build a label stack entry from label, traffic class, stack-bottom bit, and TTL.

## Control Flow
Packet classification checks EtherType with `eth_p_mpls()`. Encapsulation code builds shim entries with `mpls_entry_encode()`, while decapsulation/forwarding reads the current shim with `mpls_hdr()`.

## Dependencies
It depends on sk_buff network-header access, Ethernet protocol constants, endian helpers, and MPLS label-stack bit definitions.

## Integration Points
The header is shared by MPLS routing, lightweight tunnel encap, and drivers or netfilter paths that inspect MPLS frames.

## Risks
Label field packing must match the MPLS wire format. Consumers must ensure the skb contains at least `MPLS_HLEN` bytes before dereferencing `mpls_hdr()`.

## Test and Build Signals
Build signals are MPLS routing and tunnel code compiling. Runtime signals include correct EtherType recognition and expected label/TC/BOS/TTL values on encapsulated packets.
