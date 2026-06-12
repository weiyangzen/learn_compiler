# Research: sources/linux/net/ipv6/rpl.c

## Purpose

`rpl.c` implements helper routines for IPv6 RPL source routing header address compression and decompression. RPL source routing encodes route segments by omitting a shared prefix taken from the packet destination address. This file converts between the compressed wire-oriented `struct ipv6_rpl_sr_hdr` representation and an expanded form where each segment is a full `struct in6_addr`.

The file is intentionally small and has no module setup. It provides the data transformation used by the RPL lightweight tunnel implementation in `rpl_iptunnel.c`.

## Important APIs and Data Structures

- `struct ipv6_rpl_sr_hdr` is the RPL routing header. The file reads and writes `nexthdr`, `hdrlen`, `pad`, `type`, `segments_left`, `cmpri`, `cmpre`, `rpl_segdata`, and `rpl_segaddr`.
- `struct in6_addr` is the full IPv6 address type used as the source of decompressed segments and the destination-address prefix.
- `IPV6_PFXTAIL_LEN(x)` computes the uncompressed suffix length after a prefix of `x` bytes.
- `IPV6_RPL_BEST_ADDR_COMPRESSION` is the maximum byte-prefix compression value returned when all 16 bytes match.
- `ipv6_rpl_srh_decompress()` expands a compressed RPL SRH into a full-address SRH.
- `ipv6_rpl_srh_compress()` compresses a full-address RPL SRH relative to a destination address.

The internal helpers are `ipv6_rpl_addr_decompress()`, `ipv6_rpl_addr_compress()`, `ipv6_rpl_segdata_pos()`, `ipv6_rpl_srh_calc_cmpri()`, and `ipv6_rpl_srh_calc_cmpre()`.

## Control Flow

Decompression copies scalar SRH fields from input to output, recalculates `hdrlen` for `n + 1` full IPv6 addresses, clears padding and compression fields, then iterates over segment data. The first `n` segments use `cmpri`; the final segment uses `cmpre`. Each segment is reconstructed by copying the compressed prefix from `daddr` and the remaining suffix from `rpl_segdata`.

Compression first calculates the largest common prefix between the destination address and the non-final segment addresses with `ipv6_rpl_srh_calc_cmpri()`. It separately calculates the final segment prefix with `ipv6_rpl_srh_calc_cmpre()`. It then computes the compressed segment byte count, encodes `hdrlen` and `pad` on 8-byte boundaries, copies scalar fields, stores `cmpri` and `cmpre`, and writes each compressed address suffix into the output segment-data region.

`ipv6_rpl_segdata_pos()` centralizes indexing into the variable-length compressed segment data. It uses `cmpri`, so callers must only use it with headers whose compression fields already match the intended memory layout.

## Dependencies

The file includes `net/ipv6.h` for IPv6 address primitives and `net/rpl.h` for RPL header declarations and function prototypes. It depends on standard kernel memory copy helpers and does not allocate memory, take locks, inspect skbs, or touch network namespaces.

## Integration Points

`rpl_iptunnel.c` uses `ipv6_rpl_srh_compress()` when inserting an inline RPL SRH into packets. It constructs a temporary expanded segment list, inserts the old IPv6 destination as the last segment, and asks this helper to produce the compressed header placed into the skb.

The inverse `ipv6_rpl_srh_decompress()` is available to code that needs full segment addresses from compressed RPL headers. Within the requested subset, the compression path is the visible direct integration point.

## Risks

- The helpers assume caller-provided output buffers are large enough for the calculated expanded or compressed header. There are no local bounds checks against a buffer length.
- `ipv6_rpl_segdata_pos()` depends on `hdr->cmpri`; using it before setting the correct compression field can index the wrong location.
- `hdrlen` is encoded in 8-byte units. Any future field changes must preserve the padding calculation or the produced SRH will be malformed.
- The prefix comparison functions return byte-prefix lengths, not bit-prefix lengths. This matches the local encoding logic but should not be confused with IPv6 routing prefix lengths.
- `n` represents the number of non-final entries before the last segment, so loops over `i < n` plus one final segment are easy to misuse.

## Test/Build Signals

- Build coverage requires `net/rpl.h` declarations to match the implemented function signatures and the layout assumptions for `struct ipv6_rpl_sr_hdr`.
- Unit-style tests should round-trip compress/decompress with zero, partial, and full shared prefixes; final-segment compression differing from non-final compression; and segment data lengths requiring padding.
- Boundary tests should include the maximum compression value of 15, no common prefix, a single segment, and multiple segments with different first mismatching bytes.
- Integration tests should verify that `rpl_iptunnel.c` produces an SRH accepted by its own validation and that packet destination rewriting plus compressed segment content routes to the expected first hop.
