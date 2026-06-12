# Research: sources/linux/net/batman-adv/originator.c

## Purpose
`originator.c` manages originator nodes, neighbor nodes, hard-interface neighbor nodes, per-originator VLAN state, per-originator and per-neighbor interface-specific state, route lookup helpers, periodic purging, and netlink dumps for originators and neighbors. Originators represent remote batman-adv nodes and are central to routing and forwarding decisions.

## Important APIs and Data Structures
- `bat_priv->orig_hash` is the main hashtable of `struct batadv_orig_node` entries keyed by originator MAC.
- `batadv_orig_hash_find()` looks up an originator and returns it with an increased kref.
- `batadv_orig_node_new()` initializes an originator object, untagged VLAN object, fragment buffers, multicast fields, TT fields, locks, and timers.
- VLAN APIs include `batadv_orig_node_vlan_get()`, `batadv_orig_node_vlan_new()`, and release helpers.
- Interface-specific APIs include `batadv_orig_ifinfo_get/new/release()` and `batadv_neigh_ifinfo_get/new/release()`.
- Neighbor APIs include `batadv_hardif_neigh_get()`, `batadv_neigh_node_get_or_create()`, and release helpers.
- Routing helpers include `batadv_orig_router_get()` and `batadv_orig_to_router()`.
- Maintenance APIs include `batadv_originator_init()`, `batadv_originator_free()`, and `batadv_purge_orig_ref()`.
- Dump APIs include `batadv_orig_dump()` and `batadv_hardif_neigh_dump()`.

## Control Flow
- Originator initialization allocates a 1024-bucket hash, assigns a lock class, initializes delayed purge work, and queues the first purge on the global event workqueue.
- New originator construction allocates and initializes lists, locks, kref, origin MAC, DAT address state, TT state, last-seen/reset timestamps, multicast defaults, untagged VLAN state, and fragment queues.
- Neighbor creation is layered: a per-hard-interface neighbor is found or created first, then a per-originator neighbor references it and is inserted into the originator neighbor list. Both use a first lockless lookup followed by a locked create path.
- Route lookup finds an originator by MAC, asks the selected algorithm for the router, and releases the originator reference.
- Originator release deletes and puts all neighbor, ifinfo, VLAN, and bonding-candidate references, purges multicast originator state, purges fragments in the RCU free callback, and frees TT buffers.
- Periodic purge walks the originator hash under bucket locks, removes originators timed out for twice the purge timeout, deletes gateway and TT-global state for removed originators, purges fragments, removes stale neighbors and ifinfo for down/removed interfaces, recalculates best routes through algorithm comparison, and runs gateway election.

## Dependencies
- Depends on hash utilities, fragmentation, gateway client, hard-interface state, DAT, multicast cleanup, netlink lookup helpers, routing updates, translation-table cleanup, algorithm neighbor/originator dump and comparison callbacks, RCU, krefs, spinlocks, jiffies, and workqueues.
- Uses UAPI packet constants indirectly through `main.h`.

## Integration Points
- `main.c` calls originator init/free as part of mesh lifecycle.
- `multicast_forw.c` uses `batadv_orig_to_router()` to forward native multicast packets.
- `netlink.c` exposes originator and neighbor dumps through this file.
- Routing algorithms populate and consume originator/neigh/ifinfo structures and provide comparison/dump callbacks.
- Gateway and TT subsystems are updated when originators time out.

## Risks
- Originator state has many nested krefs and RCU lists; release order is critical to avoid leaks and use-after-free.
- Purge logic holds hash bucket locks while calling cleanup paths that can interact with TT, gateway, route, and fragment state; lock ordering must stay consistent.
- Interface-specific state uses `BATADV_IF_DEFAULT` as a sentinel NULL pointer; helper put functions tolerate NULL, but accidental hardif put on sentinel-sensitive paths must remain guarded.
- Best-neighbor recalculation depends on algorithm-provided comparison behavior; algorithm bugs can surface as route churn here.
- Originator timeout and neighbor timeout thresholds directly affect route stability and stale forwarding state.

## Test and Build Signals
- Build validation should cover feature combinations for multicast and routing algorithms because fields and callbacks are conditional or algorithm-specific.
- Runtime tests should cover originator creation/lookup, duplicate neighbor creation races, VLAN validity filtering, hard-interface removal purging ifinfo/neighbors, originator timeout cleanup updating TT/gateway state, route recalculation after neighbor purge, dump behavior with and without selected hardif, and mesh shutdown canceling purge work.
