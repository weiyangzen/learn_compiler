# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_encap.c

## Purpose
Manages shared TC tunnel encapsulation and decapsulation resources for mlx5e eswitch offloads. It attaches flows to cached encap/decap objects, tracks route dependencies, reacts to neighbor and FIB changes, transitions flows between slow and fast paths, and registers a FIB notifier for tunnel route updates.

## Important APIs/Data Structures
Public APIs include `mlx5e_tc_set_attr_rx_tun`, `mlx5e_tc_encap_flows_add`, `mlx5e_tc_encap_flows_del`, `mlx5e_take_all_encap_flows`, `mlx5e_get_next_init_encap`, `mlx5e_tc_update_neigh_used_value`, `mlx5e_encap_put`, `mlx5e_detach_encap`, `mlx5e_detach_decap`, generic/options encap equality helpers, `mlx5e_dup_tun_info`, `mlx5e_attach_encap`, `mlx5e_attach_decap`, `mlx5e_attach_decap_route`, `mlx5e_detach_decap_route`, `mlx5e_tc_tun_encap_dests_set`, `mlx5e_tc_tun_encap_dests_unset`, `mlx5e_tc_tun_init`, and `mlx5e_tc_tun_cleanup`.

`struct mlx5e_route_key` keys route tracking by IP version and endpoint IP. `struct mlx5e_route_entry` tracks valid route state, attached encap entries, decap flows, tunnel device ifindex, and refcount. `struct mlx5e_tc_tun_encap` owns the FIB notifier, route table spinlock, route-table timestamp, and hash table.

## Control Flow
On attach, the code builds an encap key from parsed tunnel info, reuses or allocates an encap entry, creates/updates the tunnel header through `tc_tun.c`, attaches flow destinations to packet reformat objects when valid, links flows to encap lists, and may set VF tunnel or internal-port actions. Decap attach creates or reuses L3-to-L2 reformat objects and records RX tunnel route attributes when both source and destination IPs are known.

Neighbor updates call into the exported encap-flow add/delete helpers. Valid neighbors allocate packet reformat objects and move eligible slow-path flows back to fast hardware rules. Invalid neighbors clear destination validity, remove fast-path rules, and install slow-path rules. Route/FIB events locate route entries, queue work, invalidate encap/decap flows on delete, and re-run route/header lookup on replace.

Cleanup unregisters the FIB notifier, flushes queued work on the parent workqueue, and frees the encapsulation manager.

## Dependencies
Depends on FIB notifier APIs, nexthop and IP tunnel APIs, mlx5 eswitch offload tables and locks, representor neighbor tracking, packet reformat allocation, TC flow offload/unoffload helpers, modify-header attach/detach, internal-port helpers, and tracepoints.

## Integration Points
`tc_tun.c` supplies route lookup and tunnel header creation/update. Protocol-specific tunnel files supply encap equality and header callbacks. `tc_priv.h` provides flow fields for encap, decap, route, and temporary update lists. Representor neighbor code invokes the neighbor usage and flow update helpers. FIB notifications keep route-dependent tunnel rules synchronized with kernel routing.

## Risks
This file is concurrency-sensitive: it mixes RCU traversal, refcounts, eswitch mutexes, route spinlocks, RTNL locking, flow completions, and async work. Flow transitions must preserve post-actions and modify headers when moving between slow and fast paths. Duplicate encap actions are rejected. Route-table timestamp handling exists to catch races between creating route entries and FIB events. Unsupported steering modes, VF tunnel routes, or internal-port combinations can reject offload.

## Test/Build Signals
Runtime tests should cover encap reuse, duplicate encap rejection, unresolved neighbor slow path, neighbor resolution fast-path reoffload, route delete invalidation, route replace reoffload, decap route lookup, VF tunnel destination rewriting, OVS internal ports, and cleanup with pending FIB work. Build signals include FIB notifier and eswitch symbols.
