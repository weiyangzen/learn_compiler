# Research: sources/linux/net/ipv6/calipso.c

## Purpose
`calipso.c` implements the IPv6 CALIPSO hop-by-hop security label option used by NetLabel. It stores DOI definitions, validates and generates CALIPSO TLVs, maps MLS levels/categories between packet format and LSM security attributes, and attaches/removes labels on sockets, request sockets, and sk_buffs.

## Important APIs/data structures
DOIs are represented by `struct calipso_doi` entries on `calipso_doi_list`, protected by `calipso_doi_list_lock`, RCU, and refcounts. Label mapping cache entries are `struct calipso_map_cache_entry` objects in per-bucket `struct calipso_map_cache_bkt` lists. The exported integration object is `ops`, a `struct netlbl_calipso_ops` registered with NetLabel.

## Control flow
`calipso_init()` initializes cache buckets and registers NetLabel operations. DOI add/remove/get/put functions maintain the global DOI list and audit results. Validation recomputes the option CRC with the CRC field zeroed and confirms that the DOI exists. Attribute setters build or edit IPv6 hop options using `calipso_opt_insert()`/`calipso_opt_del()` and update socket tx options. Packet setters may grow or shrink the skb around a hop-by-hop header while updating payload length.

## Dependencies
The file depends on NetLabel, LSM security attributes, IPv6 option helpers, CRC-CCITT, audit logging, skbuff copy-on-write/headroom manipulation, socket tx option management, RCU, spinlocks, and category bitmap helpers.

## Integration points
`exthdrs.c` calls `calipso_validate()` for inbound hop-by-hop CALIPSO TLVs. NetLabel calls the registered `netlbl_calipso_ops` for DOI management and label get/set/delete on sockets, request sockets, and packets.

## Risks
The main risks are TLV length/alignment mistakes, stale DOI/cache references, incorrect CRC calculation, and skb header movement bugs when inserting or deleting labels. Since labels are security policy data, category mapping errors can become access-control bypasses or false denials.

## Test/build signals
Build signals are successful `calipso_init()` and `netlbl_calipso_ops_register(&ops)`. Tests should cover DOI add/remove/walk auditing, CRC rejection, socket label insertion/deletion, packet label insertion/deletion with and without existing hop options, category maps, cache invalidation, and teardown via `calipso_exit()`.
