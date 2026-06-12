# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/metadata.c

## Purpose
This file manages host-side metadata for Flower flow offloads. It allocates and recycles stats context IDs and mask IDs, maps stats contexts back to flow payloads, stores flow payloads in rhashtables, receives firmware stats updates, and initializes/cleans Flower metadata tables.

## Important APIs/Data Structures
- `struct nfp_mask_id_table` records a hashed mask, reference count, and firmware mask ID.
- `struct nfp_fl_stats_ctx_to_flow` maps a firmware stats context ID to `struct nfp_fl_payload`.
- `stats_ctx_table_params`, `nfp_flower_table_params`, `merge_table_params`, `nfp_zone_table_params`, `nfp_ct_map_params`, and `neigh_table_params` define rhashtable behavior.
- Public APIs include `nfp_compile_flow_metadata()`, `nfp_modify_flow_metadata()`, `__nfp_modify_flow_metadata()`, `nfp_flower_search_fl_table()`, `nfp_flower_get_fl_payload_from_ctx()`, `nfp_flower_rx_flow_stats()`, `nfp_flower_metadata_init()`, and `nfp_flower_metadata_cleanup()`.

## Control Flow
- Stats context allocation first consumes unallocated IDs across memory units, then uses the recycled circular buffer. Release pushes IDs back into the free ring.
- Mask allocation similarly consumes initial IDs, then reuses released IDs only after `NFP_FL_MASK_REUSE_TIME_NS` has elapsed.
- `nfp_compile_flow_metadata()` allocates a stats context, inserts a context-to-flow entry, allocates or references a mask ID unless the flow is a pre-tunnel rule, sets flow version/cookie/context fields, writes the mask ID into the key, initializes stats, and rejects duplicate flow cookies on the same netdev.
- `nfp_modify_flow_metadata()` bumps the flow version, releases mask and stats metadata, removes the stats context map entry, and returns the stats ID to the ring.
- `nfp_flower_rx_flow_stats()` walks firmware stats frames and accumulates packet/byte counters under `stats_lock`.
- Init constructs all hash tables and rings; cleanup frees tables, stats storage, and ID buffers.

## Dependencies
- Includes kernel hash, jhash, rhashtable, circ_buf, vmalloc, math64, pkt_cls, and random seed helpers.
- Depends on `main.h`, `cmsg.h`, `conntrack.h`, and `../nfp_app.h`.
- Calls conntrack cleanup helpers when destroying zone entries and uses generic rhashtable cleanup callbacks.

## Integration Points
- `offload.c` calls metadata allocation during add/merge and metadata release during delete/merge removal.
- Firmware stats control messages are consumed here and later exposed through TC stats paths.
- Mask ID management coordinates host mask reuse with firmware by setting `NFP_FL_META_FLAG_MANAGE_MASK` in rule metadata.
- Conntrack and neighbour rhashtable params are exported for related Flower subsystems.

## Risks
- Mask table lookup stores only the jhash key and does not compare the full mask bytes, so hash collision behavior is a correctness risk inherent to this implementation.
- Circular buffer sizes must remain powers of two for the head/tail wrapping logic.
- Metadata release must happen on every add failure after allocation or stats/mask IDs leak.
- Duplicate flow detection occurs after stats and mask allocation, so its error path must unwind both.
- `nfp_flower_rx_flow_stats()` trusts stats context IDs enough to index `priv->stats`; malformed firmware messages could corrupt accounting if IDs are out of range.

## Test/Build Signals
- Build coverage comes from rhashtable parameter users in Flower, conntrack, and tunnel code.
- Runtime signals include successful add/delete cycles without mask or stats ID exhaustion, stable TC stats reads, and clean module/app teardown without non-empty rhashtable warnings.
- Failure signals include extack messages for stats context allocation, mask ID allocation, duplicate flow entries, and WARN_ON paths during rhashtable removal.
