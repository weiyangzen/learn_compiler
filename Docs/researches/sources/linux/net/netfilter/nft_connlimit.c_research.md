# Research: sources/linux/net/netfilter/nft_connlimit.c

## Purpose
`nft_connlimit.c` implements the nftables `connlimit` expression and object. It limits rule matching based on the number of active conntrack entries tracked in a per-expression or per-object `nf_conncount_list`.

## Important APIs/data structures
The central private structure is `struct nft_connlimit`, containing an `nf_conncount_list *list`, a `limit`, and an `invert` flag. Shared helpers are `nft_connlimit_do_eval()`, `nft_connlimit_do_init()`, `nft_connlimit_do_destroy()`, and `nft_connlimit_do_dump()`. It registers both `nft_connlimit_type` and `nft_connlimit_obj_type`.

## Control flow
Init requires `NFTA_CONNLIMIT_COUNT`, parses optional `NFT_CONNLIMIT_F_INV`, allocates the conncount list, initializes it, and obtains conntrack namespace support with `nf_ct_netns_get()`. Evaluation calls `nf_conncount_add_skb()` for the packet, runs list GC if the connection already exists, drops on other errors, reads the list count, and sets `NFT_BREAK` when the limit comparison fails under the selected inversion. Object and expression paths share this logic. Clone allocates a fresh list and copies limit/invert without taking a conntrack namespace reference; clone destruction correspondingly frees only conncount state.

## Dependencies
The file depends on nf_tables expression/object registration and conntrack count helpers: `nf_conncount_add_skb()`, `nf_conncount_gc_list()`, `nf_conncount_cache_free()`, and `nf_ct_netns_get/put()`.

## Integration points
It integrates as expression name `connlimit` and object type `NFT_OBJECT_CONNLIMIT`. The object update path can replace `limit` and `invert` in place with `WRITE_ONCE()`, allowing live object updates while evaluation reads with `READ_ONCE()`.

## Risks
The packet path can drop traffic on conncount errors other than duplicate entry. Correct namespace reference pairing is critical on expression/object init and destroy. Clone semantics intentionally avoid conntrack namespace ownership, so using the wrong destroy callback for clones would misbalance refs. Soft-limit behavior depends on GC refreshing `list->count` after closed connections.

## Test/build signals
Build requires conntrack and `nf_conntrack_count`. Runtime signals include rules and stateful objects with normal and inverted flags, active connection count changes after connection close and GC, clone path behavior during rule replacement, and module aliases for `connlimit` expression and `NFT_OBJECT_CONNLIMIT`.
