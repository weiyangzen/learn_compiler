# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/conntrack.c

## Purpose
`flower/conntrack.c` implements NFP Flower conntrack offload by merging multiple software flow rules into one hardware flow. It recognizes pre-CT TC rules, post-CT TC rules, and nft flowtable entries, checks that their matches/actions are compatible, builds combined Flower payloads, offloads them to firmware, and keeps stats and lifetime relationships synchronized.

## Important APIs/data structures
The file exports rhashtable params for TC merge and nft merge tables and implements the public APIs declared in `conntrack.h`: `is_pre_ct_flow()`, `is_post_ct_flow()`, `nfp_fl_ct_handle_pre_ct()`, `nfp_fl_ct_handle_post_ct()`, `nfp_fl_create_new_pre_ct()`, `nfp_fl_ct_stats()`, `nfp_fl_ct_handle_nft_flow()`, `nfp_fl_ct_del_flow()`, and `nfp_fl_ct_clean_flow_entry()`.

Key internal structures are the zone table entry, per-flow CT entry, TC merge entry, nft+TC merge entry, and cookie map entry. The generated hardware flow is a normal `struct nfp_fl_payload`, inserted into `priv->flow_table` with a synthetic cookie derived from the payload pointer with the low bit set.

## Control flow
Flow classification treats a chain-zero CT action without tracked state as pre-CT and tracked established state, or NAT post-CT with `ct clear`, as post-CT. Pre-CT handling finds the CT action and goto action, creates or finds the zone, registers an nft flowtable callback for that zone, copies the flow into a CT entry, and attempts merges with existing post-CT entries. Post-CT handling validates unsupported OVS internal egress, handles exact or wildcard CT zones, creates a CT entry, and attempts merges with matching pre-CT entries.

`nfp_ct_do_tc_merge()` checks pre/post chain compatibility, runs `nfp_ct_merge_check()`, creates a TC merge entry, and then tries it against existing nft entries. `nfp_ct_do_nft_merge()` validates action conflicts, pre/nft/post match compatibility, CT metadata consistency, and multi-zone extra checks; it either creates the next generated pre-CT entry for recirculation or calls `nfp_fl_ct_add_offload()`.

`nfp_fl_ct_add_offload()` calculates the union of key layers across all participating rules, allocates a Flower payload, compiles merged match keys/masks layer by layer, accounts for tunnel destinations, merges actions into a synthetic flow rule through `nfp_fl_merge_actions_offload()`, compiles metadata, inserts into the Flower table, and sends `FLOW_ADD`. Delete tears this down through `nfp_fl_ct_del_offload()` and cleanup helpers.

Stats flow walks merge children, pulls hardware stats by host context, updates cached stats on related pre/post/nft parents, handles linked tunnel-merged flows, resets hardware counters, and reports cached values back to the original TC/nft stats request.

## Dependencies
The implementation depends on TC CT, CSUM and flower rule APIs, netfilter flowtable callbacks, rhashtable/list infrastructure, Flower match/action compilers, tunnel offload bookkeeping, metadata allocation, flow-table insertion/removal, and representor port accounting.

## Integration points
Flower setup code routes CT-related TC rules into this file instead of normal offload. `nf_flow_table_offload_add_cb()` registers `nfp_fl_ct_handle_nft_flow()` so nft flowtable replace/destroy/stats callbacks can participate in NFP offload. The generated payloads are transmitted through the normal Flower CMSG `FLOW_ADD`/`FLOW_DEL` path and stored in the normal Flower flow table.

## Risks
Merge correctness is the central risk. `nfp_ct_merge_check()` must account for masked overlap and prior mangle actions so merged keys do not match traffic that none of the original rules intended. NAT allows selected IP/port checks to be skipped in pre/post comparisons, relying on nft checks later. Actions from nft and pre/post rules are filtered and reordered; unsupported VLAN/MPLS combinations must stay rejected. Lifetime is fragile because objects are linked into several lists and rhashtables, and some cleanup paths return early if firmware delete fails. Wildcard zones and recursive CT zones add further edge cases.

## Test/build signals
Build coverage requires Flower, TC CT, and netfilter flowtable support. Runtime tests should cover pre/post/nft add order permutations, duplicate nft callbacks, wildcard CT zones, NAT and mangle merges, unsupported VLAN/MPLS action conflicts, multi-zone recirculation up to the configured limit, generated flow add/delete, tunnel offload references, and stats propagation to all original flows.
