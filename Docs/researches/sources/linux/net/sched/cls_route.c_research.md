# Research: sources/linux/net/sched/cls_route.c

## Purpose
`cls_route.c` implements the TC `"route"`/route4 classifier, which matches packets using routing realm/classid data (`dst->tclassid`) and incoming-interface information. It predates newer classifiers and optimizes repeated lookups with a small fastmap cache.

## Important APIs and Data Structures
- `cls_route4_ops` registers classifier kind `"route"`.
- `struct route4_head` stores a 16-entry fastmap and 257 top-level table slots.
- `struct route4_bucket` stores 33 chains: 16 `from` buckets, 16 `iif` buckets, and one wildcard bucket.
- `struct route4_filter` stores route id, iif, TC result/extensions, handle, bucket pointer, owning proto, and deferred work.
- `to_hash()` and `from_hash()` encode/decode handle layout into table and bucket indexes.

## Control Flow
`route4_init()` allocates the head. `route4_classify()` reads `skb_dst(skb)->tclassid` and `inet_iif(skb)`, checks the fastmap, then searches the `to` bucket in priority order: exact `from`, `iif`, wildcard. If no match is found for the exact `to`, it retries with wildcard `to` by switching to table slot 256 and clearing the low id bits. Successful no-action matches are cached; action failures avoid caching.

`route4_change()` requires a nonzero handle and options, allocates a replacement filter, initializes extensions, and delegates handle construction and validation to `route4_set_parms()`. It inserts the filter into sorted bucket order, keeps destination metadata for the block, resets fastmap, and removes any replaced filter.

Deletion unlinks a filter, resets fastmap to avoid stale cached pointers, unbinds class state, queues deferred filter cleanup, and frees empty buckets. Destroy walks all buckets and filters and frees them.

## Dependencies
The classifier depends on route/dst metadata, `inet_iif()`, TC extensions, class binding, netlink parsing, RCU lists, and a spinlock-protected fastmap. It uses `tcf_block_netif_keep_dst()` so route metadata remains available.

## Integration Points
User space configures `TCA_ROUTE4_TO`, `TCA_ROUTE4_FROM`, `TCA_ROUTE4_IIF`, and `TCA_ROUTE4_CLASSID`. It plugs into classful TC through `tcf_result` and into actions through `TCA_ROUTE4_ACT`/`TCA_ROUTE4_POLICE`.

## Risks
Handle encoding is compact and error-prone: `from` and `fromif` are mutually exclusive, wildcard values have special meanings, and replacement rejects constructed handle mismatches. Fastmap entries must be cleared on changes and deletes or classification could use stale filters. Matching depends on `skb_dst()` and route classid availability; packets without dst metadata cannot match.

## Test/Build Signals
Build signal is registration of the `"route"` classifier. Runtime tests should cover exact `to/from`, `to/iif`, wildcard-from, wildcard-to fallback, action execution, class binding, replacement with same handle, invalid `from` plus `iif`, bucket cleanup after delete, and fastmap behavior after updates.
