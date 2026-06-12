# Research: sources/linux/net/dsa/port.c

## Purpose
This file implements operations on a single DSA port. It translates bridge, LAG, VLAN, FDB, MDB, MST, MRP, HSR, MTU, PHYLINK, and conduit-affinity changes into switch driver callbacks and DSA notifier events, while maintaining per-port software state.

## Important APIs and Data Structures
The exported internal API surface includes port enable/disable, STP/MST state, bridge join/leave, LAG join/leave/change, VLAN filtering, ageing time, bridge flags, FDB/MDB/VLAN add/delete variants, MRP helpers, PHYLINK create/destroy, shared-port link registration, HSR join/leave, tag_8021q VLAN operations, host flood control, and `dsa_port_change_conduit()`.

Key state lives in `struct dsa_port`: bridge and LAG pointers, CPU-port affinity, VLAN filtering and learning state, STP state, host address/VLAN lists, PHYLINK handle, user netdev, and switch/port indices.

## Control Flow
Most operations either call a direct switch driver callback or create a notifier info structure and call `dsa_tree_notify()` through `dsa_port_notify()`. Bridge join allocates or refcounts a `struct dsa_bridge`, broadcasts bridge join, offloads the bridge port to switchdev, then syncs bridge flags, STP state, VLAN filtering, and ageing time. Bridge leave unoffloads first, broadcasts leave, destroys bridge state, and restores standalone flags/state/VLAN filtering.

LAG join creates/refcounts a `struct dsa_lag`, notifies the tree, and joins the bridge if the LAG is already under one. VLAN filtering validates VLAN-upper conflicts and global-filtering constraints before calling the driver and updating user VLAN management. FDB/MDB/VLAN helpers choose bridge, standalone, host, or LAG database contexts and notify the switch layer. `dsa_port_change_conduit()` is a multi-stage migration: unoffload bridge, remove VLANs and host addresses from the old CPU path, assign the new conduit, restore addresses/VLANs/bridge, and roll back on failure.

PHYLINK helpers create link-management instances for shared CPU/DSA ports, with compatibility workarounds for legacy device trees lacking required link descriptions.

## Dependencies
The file depends on bridge, switchdev, netdevice, OF/MDIO, PHYLINK, DSA core helpers, switch notifier definitions, tag_8021q helpers, and user netdev helpers.

## Integration Points
`dsa.c` calls these helpers during port setup/teardown. `user.c` and netdevice notifiers use them for runtime bridge/LAG/VLAN/FDB changes. `switch.c` consumes the notifier events emitted here. `conduit.c` uses LAG and timestamp support helpers.

## Risks
Rollback paths in conduit migration and bridge/LAG join must keep hardware and software state synchronized. VLAN filtering can be global to a switch, so per-port requests may be rejected if other bridges disagree. Shared-port PHYLINK validation intentionally rejects incomplete modern device trees. Host FDB/MDB operations also touch conduit unicast/multicast lists and may fail independently of switch programming.

## Test and Build Signals
Runtime signals include successful bridge/LAG offload, extack messages for unsupported MST/VLAN filtering/conduit changes, correct FDB/MDB/VLAN programming, clean rollback after injected driver errors, PHYLINK creation for CPU/DSA ports, and no stale address/VLAN cleanup warnings on switch release.
