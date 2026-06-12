# Research: sources/linux/net/xfrm/xfrm_inout.h

## Purpose
`xfrm_inout.h` contains shared inline helpers for extracting inner IP header metadata before XFRM encapsulation/decapsulation and rebuilding BEET-mode IPv4/IPv6 headers afterward.

## Important APIs/data structures
- `xfrm4_extract_header()` saves IPv4 header length, ID, fragment offset, TOS, TTL, option length, and clears IPv6 flow-label storage in `XFRM_MODE_SKB_CB`.
- `xfrm6_extract_header()` saves IPv6 header length, TOS, hop limit, and flow label.
- `xfrm6_beet_make_header()` rebuilds the fixed IPv6 BEET header fields from `XFRM_MODE_SKB_CB`.
- `xfrm4_beet_make_header()` rebuilds the fixed IPv4 BEET header fields from `XFRM_MODE_SKB_CB`.

## Control flow
Output paths call extract helpers before moving headers to make room for transform headers. Input paths call BEET make helpers after decapsulation to reconstruct the inner packet header from saved metadata and state selectors.

## Dependencies
The header depends on IPv4/IPv6 header definitions, DS field helpers, and XFRM skb control block layout. IPv6 extraction is conditional on IPv6 support and warns if called without it.

## Integration points
`xfrm_input.c`, `xfrm_output.c`, and `xfrm_iptfs.c` include this header for common tunnel/BEET metadata handling. It is part of the contract between XFRM mode preparation and mode restoration.

## Risks
The helpers assume `skb` network headers are correctly positioned. Incorrect control-block metadata can corrupt rebuilt BEET packets. IPv4 options and IPv6 flow-label/TOS handling must stay aligned with tunnel and BEET semantics.

## Test/build signals
Build with IPv4 and IPv6 XFRM modes. Runtime signals include correct BEET encapsulation/decapsulation, preserved IPv4 TOS/TTL/fragment metadata, preserved IPv6 DS field/hop limit/flow label, and no warnings from IPv6 helpers in unsupported configurations.
