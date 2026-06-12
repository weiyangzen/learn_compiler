# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/conntrack.h

## Purpose
`flower/conntrack.h` declares the data model and APIs for Flower conntrack offload merging. It connects TC pre-CT rules, nft flowtable entries, and TC post-CT rules into synthetic Flower offloads.

## Important APIs/data structures
`struct nfp_fl_ct_zone_entry` owns all conntrack state for a zone: pre-CT entries, post-CT entries, nft entries, TC merge table, nft+TC merge table, associated `nf_flowtable`, and counts.

`struct nfp_fl_ct_flow_entry` stores a copied or referenced flow rule, original cookie, chain/goto indexes, netdev, zone pointer, cached stats, tunnel action copy offset, flags for NAT/mangle, and child merge links. `enum ct_entry_type` distinguishes pre-CT, nft, and post-CT entries.

`struct nfp_fl_ct_tc_merge` links a compatible pre-CT and post-CT pair. `struct nfp_fl_nft_tc_merge` links that TC merge with an nft entry and may own a generated Flower payload. `struct nfp_fl_ct_map_entry` maps original cookies to CT entries for delete/stats callbacks.

`COMPARE_UNMASKED_FIELDS()` is the shared compatibility macro for masked-key conflict checks. Extern rhashtable params define key shapes for zone, cookie map, TC merge, and nft merge tables.

## Control flow
The header declares classifiers `is_pre_ct_flow()` and `is_post_ct_flow()`, handlers for pre-CT/post-CT/nft callbacks, recursive pre-CT creation for multi-zone recirculation, cleanup, delete, and stats functions. Concrete flow is implemented in `conntrack.c`.

## Dependencies
It depends on netfilter flowtable structures, Flower private types from `main.h`, rhashtable/list infrastructure, flow rules, and TC flower offload types.

## Integration points
Flower TC setup uses the classifier and handler functions to divert conntrack-related rules into this merge path. Netfilter flowtable offload callbacks call `nfp_fl_ct_handle_nft_flow()`. Delete and stats callbacks resolve cookies through `nfp_fl_ct_map_entry`.

## Risks
The ownership graph is complex: entries participate in lists and rhashtables at multiple levels. Recursive multi-zone support is bounded by `NFP_MAX_RECIRC_CT_ZONES`; exceeding that limit prevents further generated pre-CT entries. The header documents copied nft flow rules because nft callback data does not outlive the callback.

## Test/build signals
Build coverage requires netfilter flowtable and Flower conntrack users. Runtime signals include correct creation/deletion counts per zone, successful TC and nft merge table insertions/removals, stats propagation to all parent rules, and no stale map entries after flow deletion.
