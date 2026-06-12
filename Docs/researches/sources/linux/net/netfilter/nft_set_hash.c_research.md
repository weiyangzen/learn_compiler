# Research: sources/linux/net/netfilter/nft_set_hash.c

## Purpose
`nft_set_hash.c` implements nftables hash-based set backends. It provides a dynamic `rhashtable` backend for timeout/evaluation/dynset-capable sets, a fixed hlist hash backend for pre-sized sets, and a fast 32-bit-key variant.

## Important APIs/Data Structures
Dynamic hashing uses `struct nft_rhash`, `struct nft_rhash_elem`, `struct nft_rhash_cmp_arg`, and `nft_rhash_params`. Fixed hashing uses `struct nft_hash` and `struct nft_hash_elem`. Exported set types are `nft_set_rhash_type`, `nft_set_hash_type`, and `nft_set_hash_fast_type`. Lookup entry points include `nft_rhash_lookup()`, `nft_hash_lookup()`, and `nft_hash_lookup_fast()`.

## Control Flow
The rhash backend initializes an rhashtable with key length and an optional GC worker. Lookups compare key, dead state, expiry, and generation activity. Inserts use `rhashtable_lookup_get_insert_key()` and report duplicates. Dynset updates allocate a new element on miss and handle concurrent insertion races. Walk has read-only and update variants; update walks snapshot entries with an llist so callbacks can sleep. GC scans the rhashtable, marks expired/dead/eval-needed elements, queues async GC transactions, and reschedules delayed work.

The fixed hash backend allocates a bucket array sized from the expected set size, seeds jhash randomly, inserts into hlist buckets after duplicate checks, walks all buckets, and destroys elements by bucket traversal. The fast variant specializes lookup for 4-byte keys with `jhash_1word()`.

## Dependencies
The file depends on Linux rhashtable, hlist, jhash, delayed workqueues, nf_tables generation/timeout/GC helpers, dynset allocation, and RCU traversal.

## Integration Points
`nft_set_rhash_type` supports maps, objects, timeouts, and evaluated expressions, including update/delete operations for dynsets. `nft_set_hash_type` and `_fast_type` support maps and objects for static pre-sized sets. The nf_tables set selection logic uses estimate functions to choose among these backends.

## Risks
Rhashtable walks can restart on resize and must tolerate `-EAGAIN`. GC races with ruleset updates are guarded by `gc_seq`; stale walks are retried. `nft_rhash_deactivate()` returns `&he->priv` after lookup and assumes a hit, so callers rely on prior validation and active-state expectations. Fixed hash requires a size hint; estimate rejects zero-size sets. Correct generation masking is essential for transaction consistency.

## Test/Build Signals
Tests should cover rhash lookup/insert/delete/update, timeout GC, dynset race behavior, update walk reentrancy rejection, fixed hash duplicate handling, fast 32-bit lookups, bucket sizing, destruction cleanup, and estimate selection for key length and feature combinations.
