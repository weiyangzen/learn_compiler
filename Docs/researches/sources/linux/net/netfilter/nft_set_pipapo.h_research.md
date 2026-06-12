# Research: sources/linux/net/netfilter/nft_set_pipapo.h

## Purpose
`nft_set_pipapo.h` defines the core constants, memory layout, and inline helpers for the PIPAPO nftables set backend. It is shared by the generic C implementation and the AVX2 implementation.

## Important APIs/Data Structures
The header defines field limits such as `NFT_PIPAPO_MAX_FIELDS`, `NFT_PIPAPO_MIN_FIELDS`, `NFT_PIPAPO_MAX_BYTES`, group widths, lookup-table size thresholds, mapping-table bit packing, and alignment helpers. Major data structures are `union nft_pipapo_map_bucket`, `struct nft_pipapo_field`, `struct nft_pipapo_scratch`, `struct nft_pipapo_match`, `struct nft_pipapo`, and `struct nft_pipapo_elem`. It declares `pipapo_refill()` and defines inline bucket-intersection helpers for 4-bit and 8-bit grouping plus `pipapo_estimate_size()` and `pipapo_resmap_init()`.

## Control Flow
The header does not register code itself, but its helpers define the lookup algorithm's inner loop. `pipapo_resmap_init()` prepares the first result bitmap. `pipapo_and_field_buckets_4bit()` and `_8bit()` intersect selected lookup buckets into the current bitmap for each field. `pipapo_estimate_size()` predicts worst-case memory from field count, field lengths, set size, lookup buckets, and mapping buckets.

## Dependencies
It depends on Linux log2 helpers, IPv6 address sizing for maximum field length, nf_tables register counts, bitmap operations from including C files, and optional `NFT_PIPAPO_ALIGN` supplied by the AVX2 header.

## Integration Points
Both `nft_set_pipapo.c` and `nft_set_pipapo_avx2.c` include this header. The alignment macros allow vectorized lookup tables to be padded and aligned without changing generic data structure users.

## Risks
The include guard is written as `#ifndef _NFT_SET_PIPAPO_H` without a visible `#define _NFT_SET_PIPAPO_H` in this snapshot, so repeated inclusion would not be prevented. Mapping-table packing differs between 64-bit and 32-bit builds. Size estimation intentionally uses worst-case expansion, but any arithmetic mistake affects backend selection and memory accounting.

## Test/Build Signals
Build should cover 32-bit and 64-bit targets, AVX2 and non-AVX2 alignment, field lengths up to IPv6 address width, maximum field counts tied to `NFT_REG32_COUNT`, and static assertions for group widths and mapping bit sizes.
