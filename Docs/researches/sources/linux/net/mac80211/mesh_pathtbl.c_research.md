# Research: sources/linux/net/mac80211/mesh_pathtbl.c

## Purpose

`mesh_pathtbl.c` implements mac80211 mesh path tables, mesh portal/proxy path tables, gate tracking, pending-frame queues, route deletion/expiry, and mesh fast transmit cache management. It is the storage and lifetime layer used by HWMP and peer-link code.

## Important APIs and Data Structures

- `mesh_rht_params` and `fast_tx_rht_params` configure rhashtables for `struct mesh_path` by destination address and `struct ieee80211_mesh_fast_tx` by fast-tx key.
- `mesh_table_init()` and `mesh_table_free()` manage table walk lists, gate lists, counters, locks, and rhashtable lifetime.
- `mesh_path_new()` initializes a path with destination, queue, timer, lock, and default RANN sender.
- Lookup APIs include `mesh_path_lookup()`, `mpp_path_lookup()`, `mesh_path_lookup_by_idx()`, and `mpp_path_lookup_by_idx()`.
- Mutation APIs include `mesh_path_add()`, `mpp_path_add()`, `mesh_path_del()`, `mesh_path_flush_by_nexthop()`, `mesh_path_flush_by_iface()`, and `mesh_path_expire()`.
- `mesh_path_assign_nexthop()` installs the RCU next-hop pointer and rewrites queued frame headers.
- Gate APIs include `mesh_path_add_gate()`, `mesh_gate_num()`, `mesh_path_send_to_gates()`, and internal `mesh_gate_del()`.
- Pending-frame APIs include `mesh_path_tx_pending()`, `mesh_path_discard_frame()`, `mesh_path_flush_pending()`, and gate queue transfer helpers.
- Fast-xmit APIs include `mesh_fast_tx_get()`, `mesh_fast_tx_cache()`, `mesh_fast_tx_gc()`, `mesh_fast_tx_flush_mpath()`, `mesh_fast_tx_flush_sta()`, and `mesh_fast_tx_flush_addr()`.

## Control Flow

Path table initialization creates separate mesh path and MPP path tables plus a fast-tx cache. Route creation validates that destinations are neither local nor multicast, enforces `MESH_MAX_MPATHS` for mesh paths, allocates a path object, then inserts it into the rhashtable and table walk list under `walk_lock`. Lookups run through the rhashtable and opportunistically clear `MESH_PATH_ACTIVE` when an active, non-fixed path has expired.

Next-hop assignment is performed under `mpath->state_lock`; it updates `mpath->next_hop` with RCU assignment and rewrites all skbs queued for that path so they can later be submitted. When HWMP activates a path, `mesh_path_tx_pending()` drains the path queue into mac80211 pending TX.

Gate fallback copies or moves unresolved frames from a failed path to active gate paths. `prepare_for_gate()` adds mesh address extension fields when needed and rewrites RA/TA/mesh DA so frames can be forwarded through a gate. With multiple gates, frames are copied across gate queues; with one gate, they are moved.

Deletion removes a path from the walk list and rhashtable, flushes affected fast-tx cache entries, marks the path deleted/resolving, removes gate membership, shuts down the path timer, decrements counters, flushes queued data/PREQ entries, and frees with RCU. Peer-link teardown deletes paths whose next hop is the lost `sta_info`, and interface teardown flushes both path tables.

Fast-tx caching builds a cached mac80211 fast TX header plus mesh/RFC1042 headers after validating QoS data, path type, next hop, key offload suitability, cipher support, and cache size. Cache hits refresh the underlying path and drop stale entries if the path is inactive or expired. Garbage collection removes old entries when the cache crosses the threshold.

## Dependencies

This file depends on kernel rhashtable, RCU, hlist, spinlock, skb queue, random/list/string helpers, `net/mac80211.h`, `wme.h`, `ieee80211_i.h`, and `mesh.h`. It calls TX and skb helpers from mac80211, MPS frame flagging from `mesh_ps.c`, HWMP PERR TX from `mesh_hwmp.c`, and peer-link state indirectly via `sta_info` next-hop pointers.

## Integration Points

- HWMP calls path lookup/add/assign/activate, pending TX, gate fallback, and path deletion/expiry during route discovery and failure handling.
- Peer-link code calls `mesh_path_flush_by_nexthop()` when a peer leaves `ESTAB` and `mesh_plink_broken()` deactivates paths and emits PERRs.
- MPP/proxy handling uses `mpp_path_add()` and `mpp_path_lookup()` and flushes fast-tx entries when proxy ownership changes.
- Fast TX code outside this file uses cached entries from `mesh_fast_tx_get()` and relies on flush APIs when paths, peers, or destination ownership change.
- Interface lifecycle code calls `mesh_pathtbl_init()` and `mesh_pathtbl_unregister()`.

## Risks

- Path objects are visible through rhashtable, walk lists, gate lists, timers, queues, and fast-tx entries; deletion must update every structure and wait through RCU before `sta_info` or path memory becomes unreachable.
- `mesh_path_move_to_queue()` copies skbs with `GFP_ATOMIC` and can stop early on allocation failure or full gate queue, leaving some frames unsent or dropped later.
- `prepare_for_gate()` assumes a valid active gate next hop and enough skb headroom for address-extension insertion.
- Fast-tx caching has tight key/cipher/header assumptions. Stale cached entries can bypass normal path lookups unless flushes on path, MPP, or station changes are complete.
- `mesh_path_add()` increments `sdata->u.mesh.mpaths` before insert success and duplicate handling is subtle; counter correctness depends on later free paths and table semantics.
- Several functions require RCU read-side protection or specific locks by convention; misuse can race with path expiry or deletion.

## Test and Build Signals

Build signals include rhashtable parameter correctness, RCU annotations, timer shutdown APIs, and cipher-specific fast-tx branches. Runtime tests should cover path add/lookup/delete, duplicate add races, expiry, fixed paths, MPP add/proxy flush, gate insertion/removal, pending queue drain/drop, gate fallback with one and multiple gates, peer-link next-hop flush, interface teardown, and fast-tx cache hit/evict/flush behavior. Lockdep, RCU debug, KASAN, and skb leak checks are especially relevant.
