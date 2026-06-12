# Research: sources/linux/include/net/erspan.h

## Purpose
`erspan.h` defines ERSPAN header layouts and inline helpers for constructing ERSPAN Type II and Type III metadata headers over GRE.

## Important APIs/data structures
Important definitions include ERSPAN version/mask constants, `enum erspan_encap_type`, `struct erspan_base_hdr`, metadata sizes, base header accessors `set/get_session_id`, `set/get_vlan`, Type III hardware ID accessors, `erspan_hdr_len`, `tos_to_cos`, `erspan_build_header`, `erspan_get_timestamp`, `enum erspan_bso`, `erspan_detect_bso`, and `erspan_build_header_v2`.

## Control flow
Tunnel transmit/mirror code inspects the original Ethernet/IP packet, derives CoS from TOS/traffic class, preserves VLAN TCI when present, pushes ERSPAN header space onto the skb, zeroes it, fills base fields, and writes Type II index or Type III timestamp/SGT/platform metadata.

## Dependencies
It depends on IPv4/IPv6 headers, sk_buffs, Ethernet/VLAN constants, byte order, timekeeping, and UAPI ERSPAN metadata structures.

## Integration points
The header integrates GRE/ERSPAN tunnel drivers and TC mirroring paths with packet metadata construction for remote traffic analysis.

## Risks
Header bitfields are endian-specific and guarded by byte-order macros. `skb_push` assumes sufficient headroom. VLAN parsing only handles visible 802.1Q headers at skb data. Type III timestamp wraps around because it stores a 32-bit 100-usec counter.

## Test/build signals
Build coverage comes from ERSPAN tunnel users. Runtime tests should verify Type II/III header lengths, session/VLAN/HWID encoding, CoS derivation, VLAN preservation, timestamp format, and short/oversized BSO classification.
