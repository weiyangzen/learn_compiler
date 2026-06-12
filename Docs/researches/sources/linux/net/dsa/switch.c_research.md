# Research: sources/linux/net/dsa/switch.c

## Purpose
This file implements switch-wide handling for DSA notifier events. It is the dispatcher that turns tree and broadcast events from ports/user netdevs into per-switch driver operations, including bridge/LAG membership, address and VLAN programming, MTU changes, tag protocol changes, and conduit state changes.

## Important APIs and Data Structures
Public internal APIs are `dsa_tree_notify()`, `dsa_broadcast()`, `dsa_switch_register_notifier()`, `dsa_switch_unregister_notifier()`, and `dsa_vlan_find()`. The notifier callback is `dsa_switch_event()`, which switches on `DSA_NOTIFIER_*` event IDs from `switch.h`.

The file maintains refcounted software mirrors for FDB/MDB entries and VLANs on shared CPU/DSA ports and LAG FDBs, using `struct dsa_mac_addr`, `struct dsa_vlan`, and `struct dsa_db` keys.

## Control Flow
Each switch registers a raw notifier block on its tree. `dsa_tree_notify()` calls every switch notifier in a tree; `dsa_broadcast()` iterates all trees. Event handlers verify driver operation availability, determine whether the event targets this switch or a cross-chip path, and call the appropriate driver callback.

FDB, MDB, and VLAN operations use helper matching functions to decide whether to program the target user port, upstream DSA links, CPU ports, or LAGs. Shared ports are refcounted so repeated host/bridge objects do not duplicate hardware programming and are removed only after the last reference drops. VLAN add ignores `vlan->changed` on shared ports to avoid unbalanced reference bumps.

Tag protocol change events call switch driver `change_tag_protocol`, update CPU-port tag ops, refresh user tagger state, and recompute user MTUs. Separate connect/disconnect events notify taggers and optional switch callbacks. Conduit state changes forward operational state to drivers that implement `conduit_state_change`.

## Dependencies
The file depends on bridge/switchdev types, VLAN helpers, DSA core helpers, port helpers, tag_8021q helpers, tracepoints, and user netdev helpers.

## Integration Points
`port.c` emits most notifier events. `dsa.c` registers each switch notifier during switch setup and uses tree/broadcast notifications for tag protocol binding. Switch drivers receive calls through `ds->ops`. Tracepoints in `trace.h` observe address and VLAN hardware/refcount transitions.

## Risks
Incorrect matching of upstream ports can program FDB/MDB/VLAN entries on the wrong hardware path. Refcount recovery on driver delete failure resets refcounts to preserve software state, but repeated failures may leave hardware stale. Broadcast is documented as unreliable during asynchronous probe. Tagger connect/disconnect deliberately tolerates missing switch-side support but treats failed supported callbacks as errors.

## Test and Build Signals
Runtime signals include successful bridge/LAG/FDB/MDB/VLAN offload across single-chip and cross-chip trees, tracepoint evidence for refcounted shared-port entries, correct MTU/tagger updates after protocol changes, and notifier unregister without errors during teardown.
