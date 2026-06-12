# Research: sources/linux/net/netfilter/nft_set_pipapo.c

## Purpose
`nft_set_pipapo.c` implements the generic C PIPAPO nftables set backend for concatenated interval sets. PIPAPO expands ranges into rule bitmaps per field, maps matches from one field to the next, and supports atomic update through cloned match data.

## Important APIs/Data Structures
The main structures come from `nft_set_pipapo.h`: `struct nft_pipapo`, `struct nft_pipapo_match`, `struct nft_pipapo_field`, `union nft_pipapo_map_bucket`, `struct nft_pipapo_scratch`, and `struct nft_pipapo_elem`. Key functions are `pipapo_refill()`, `pipapo_get_slow()`, `nft_pipapo_lookup()`, `nft_pipapo_insert()`, `pipapo_clone()`, `pipapo_drop()`, `nft_pipapo_commit()`, `nft_pipapo_abort()`, `nft_pipapo_remove()`, and `nft_pipapo_walk()`.

## Control Flow
Lookup initializes a per-CPU scratch result bitmap, intersects lookup-table buckets selected by each field's input bytes, refills a next-field bitmap from mapping-table ranges, and on the last field resolves a matching element pointer while checking expiry and generation state. Insert creates or reuses a clone, checks full or partial overlap, validates field ranges, expands ranges into composing netmasks, inserts rule bits into each field's lookup table, reallocates scratch if bucket size grew, and fills mapping tables. Removal finds the rule ranges associated with an element, cuts those bits out of lookup tables, compacts mapping tables, and shrinks table storage opportunistically.

Transactions operate on `priv->clone`. Commit optionally scans expired entries, swaps clone into `priv->match` with RCU, queues the old match for RCU reclaim, and queues synchronous GC objects. Abort frees the clone. Walk chooses active or cloned match data depending on iterator type.

## Dependencies
The file depends on nf_tables set APIs, bitmap helpers, per-CPU scratch allocation, local BH locking, RCU pointer replacement, jiffies-based GC intervals, and optional AVX2 dispatch declared in `nft_set_pipapo_avx2.h`.

## Integration Points
It exports `nft_set_pipapo_type`, supporting interval, map, object, and timeout features, and optionally `nft_set_pipapo_avx2_type` for x86_64. The backend is selected for concatenated interval sets with at least two fields. It shares inline helpers and data structure definitions with the AVX2 implementation.

## Risks
Range expansion can produce many rules, so overflow and `NFT_PIPAPO_RULE0_MAX` checks are central. Clone/commit semantics are different from generation-mask-only backends; dataplane lookup deliberately uses genmask `0` because new elements live only in the clone until commit. Scratch memory is per-CPU and must be resized before publishing larger `bsize_max`. The local snapshot includes duplicated lines around `pipapo_resize()` and references `nft_pipapo_avx2_lookup` from this file without that prototype in the listed header, which are build-risk signals for this corpus.

## Test/Build Signals
Tests should cover concatenated exact keys, ranges, overlapping range rejection, duplicate exact entries, insert/deactivate/remove/flush transactions, abort behavior, timeout GC during commit, walking read and update iterators, scratch resize, 4-bit/8-bit table width transitions, and x86_64 AVX2 and non-AVX2 build variants.
