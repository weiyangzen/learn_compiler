# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32_parse.h

## Purpose
This header contains the parser tables and inline field-fill helpers used by cxgb4 TC u32 offload. It maps u32 key offsets for IPv4, IPv6, TCP, and UDP headers into Chelsio filter specification fields and defines supported next-header jump templates.

## Important APIs/Data Structures
- `struct cxgb4_match_field` pairs a header offset with a callback that fills a `ch_filter_specification`.
- IPv4 helpers fill TOS, fragment state, protocol, source IP, and destination IP.
- IPv6 helpers fill traffic class/protocol and four 32-bit chunks each for source and destination addresses.
- `cxgb4_fill_l4_ports()` fills source and destination L4 port match values/masks.
- `cxgb4_ipv4_fields`, `cxgb4_ipv6_fields`, `cxgb4_tcp_fields`, and `cxgb4_udp_fields` are parser tables.
- `struct cxgb4_next_header` describes u32 selector/key patterns that jump from IP headers to TCP/UDP fields.
- `struct cxgb4_link` and `struct cxgb4_tc_u32_table` store linked-bucket state, saved partial filter specs, and TID bitmaps.

## Control Flow
There is no standalone execution. `cxgb4_tc_u32.c` iterates these tables to match u32 key offsets, calls the fill callbacks, and records next-header parser tables when a knode represents a supported jump.

## Dependencies
The header relies on `struct ch_filter_specification`, TC u32 selector/key types, endian helpers, bitmap storage, and protocol constants supplied by including files and kernel headers.

## Integration Points
It is private parser infrastructure for TC u32 offload. The saved `cxgb4_link.fs` lets a linked L4 knode inherit IP-layer match fields recorded by an earlier link knode.

## Risks
The parser is offset based and intentionally limited; unsupported offsets fail the whole rule. IPv4 fragment support only accepts specific MF/DF encodings and masks. IPv6 jump support assumes a fixed 40-byte base header and does not model extension headers. Because callbacks copy raw big-endian values into filter fields, hardware field endianness assumptions must stay aligned with filter programming.

## Test/Build Signals
Tests should exercise every parser table entry, invalid offsets, IPv4 TCP/UDP IHL jumps, IPv6 fixed-header TCP/UDP jumps, L4 port masks, and cleanup of per-link `tid_map` storage allocated according to `cxgb4_tc_u32_table.size`.
