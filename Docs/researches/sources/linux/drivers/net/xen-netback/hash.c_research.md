# Research: sources/linux/drivers/net/xen-netback/hash.c

## Purpose
This file implements Xen netback packet hash support. It configures Toeplitz hashing, computes SKB software hashes from IPv4/IPv6 flow keys, maintains an optional RCU-protected hash cache, copies hash keys/mapping tables from frontend grant references, and exposes debugfs dumping when enabled.

## Important APIs/data structures
Public functions are `xenvif_set_skb_hash`, `xenvif_set_hash_alg`, `xenvif_get_hash_flags`, `xenvif_set_hash_flags`, `xenvif_set_hash_key`, `xenvif_set_hash_mapping_size`, `xenvif_set_hash_mapping`, `xenvif_dump_hash_info`, `xenvif_init_hash`, and `xenvif_deinit_hash`. It uses `struct xenvif_hash`, `struct xenvif_hash_cache`, and `struct xenvif_hash_cache_entry` from `common.h`. Hash inputs are flow tuples built from `skb_flow_dissect_flow_keys`.

## Control flow
When transmitting to the frontend, `xenvif_set_skb_hash` rejects unsupported protocols early, dissects flow keys, chooses L4 or L3 tuple data based on enabled flags, computes or retrieves a Toeplitz hash, and sets or clears the SKB hash. Cache lookup runs under RCU; cache insertion and eviction run under a spinlock and free old entries through `kfree_rcu`. Control functions validate algorithms and flags, copy key/mapping data from frontend grant references, flush cache after key changes, and double-buffer mapping updates before flipping the active selector.

## Dependencies
It depends on Xen netif Toeplitz helper generation, grant-table copy APIs, RCU lists, vmalloc-related declarations, SKB flow dissector, and `common.h` constants/state.

## Integration points
Control-ring handling in other xen-netback files calls the hash configuration functions in response to frontend requests. The data path calls `xenvif_set_skb_hash` before delivering packets where hash offload semantics matter. Debugfs can call `xenvif_dump_hash_info`.

## Risks
Grant-copy validation is critical because the frontend supplies key and mapping data. Mapping updates must reject queue IDs beyond `num_queues`. Cache tags are bounded by `XEN_NETBK_HASH_TAG_SIZE`; overlarge lengths bypass cache and return zero in one path. RCU cache sequence updates mutate `entry->seq` during read-side lookup, which relies on this being acceptable for the cache policy.

## Test/build signals
Signals include successful build with Xen netback, frontend hash algorithm/flag/key/mapping control requests returning expected status codes, SKBs receiving L3/L4 hashes for enabled IPv4/IPv6 flows, cache eviction respecting `xenvif_hash_cache_size`, and debugfs output showing algorithm, flags, key, and mapping.
