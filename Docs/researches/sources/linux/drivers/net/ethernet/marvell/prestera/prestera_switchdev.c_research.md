# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_switchdev.c

## Purpose
`prestera_switchdev.c` implements Linux switchdev offload for Prestera ports. It manages bridge objects, bridge-port membership, VLAN-aware and VLAN-unaware bridging, FDB programming, STP and bridge flags, MDB/multicast offload, switchdev notifiers, and hardware FDB event reporting.

## Important APIs and Data Structures
- Public APIs: `prestera_switchdev_init()`, `prestera_switchdev_fini()`, `prestera_bridge_port_join()`, and `prestera_bridge_port_leave()`.
- `struct prestera_switchdev` owns the switch pointer, bridge list, single-VLAN-aware-bridge guard, and switchdev notifier blocks.
- `struct prestera_bridge` stores a Linux bridge device, port list, MDB list, multicast state, VLAN filtering mode, and VLAN-unaware hardware bridge ID.
- `struct prestera_bridge_port` stores a bridge member device, VLAN list, MDB-port list, refcount, bridge flags, mrouter state, and STP state.
- `struct prestera_bridge_vlan` and `struct prestera_port_vlan` connect bridge VLAN state to Prestera port VLAN membership.
- `struct prestera_br_mdb_entry` and `struct prestera_br_mdb_port` maintain software MDB state and map it to Prestera MDB/flood-domain objects.
- `struct prestera_fdb_event_work` carries async switchdev FDB add/delete work on `swdev_wq`.

## Control Flow
Switchdev init allocates state, initializes the bridge list, creates an ordered workqueue, registers atomic and blocking switchdev notifiers, registers the Prestera FDB event handler, and programs the default ageing time.

Bridge join obtains or creates a bridge object. VLAN-aware bridges use Linux VLAN IDs directly and only one VLAN-aware bridge is supported. VLAN-unaware bridges allocate a hardware bridge ID. The port is represented by a refcounted bridge-port object, offloaded through `switchdev_bridge_port_offload()`, and for VLAN-unaware mode added to the hardware bridge with bridge flags applied.

Bridge leave flushes hardware FDB state, resets PVID or hardware bridge membership depending on mode, unoffloads the bridge port, flushes MDB state, resets bridge flags and STP state, and releases the bridge-port reference. Empty bridges are destroyed.

Switchdev attribute handling maps STP state, bridge flags, ageing time, VLAN filtering, mrouter state, and multicast-disabled state into hardware or bridge/MDB software state. VLAN object add/delete creates or destroys port VLAN hardware membership and connects it to bridge VLAN objects when the bridge is VLAN-aware.

FDB events from Linux bridge are queued to an ordered workqueue. The worker runs under RTNL, resolves the Prestera lower port, adds or deletes static FDB entries in hardware, and sends offload notifications for successful user-added entries. Hardware FDB learned/aged events are converted back to `SWITCHDEV_FDB_ADD_TO_BRIDGE` or `SWITCHDEV_FDB_DEL_TO_BRIDGE`.

MDB object add/delete maintains software MDB membership, enables hardware MDB only when multicast is enabled and at least one multicast router exists, synchronizes flood-domain ports for explicit MDB members and mrouter ports, and adjusts multicast flood settings.

## Dependencies
- Linux bridge and switchdev APIs: bridge flags, VLAN/MDB objects, switchdev notifier helpers, RTNL, netdev upper traversal, and offload/unoffload calls.
- Prestera hardware APIs for bridge, VLAN, FDB, ageing, STP, flood, locked-port, MDB, flood-domain, LAG, and event handling.
- Prestera core helpers such as `prestera_netdev_check()`, `prestera_port_dev_lower_find()`, `prestera_switch_get()`, `prestera_find_port()`, and LAG helpers.
- Kernel workqueue and notifier infrastructure.

## Integration Points
- Port upper/lower events elsewhere in the driver call `prestera_bridge_port_join()` and `prestera_bridge_port_leave()`.
- Linux bridge switchdev callbacks enter through registered notifiers for attributes, VLANs, MDBs, and FDB operations.
- Hardware FDB notifications integrate back into the Linux bridge learning model.
- MDB handling integrates with Prestera flood-domain objects so multicast router ports and MDB member ports receive the correct groups.
- LAG-aware FDB and multicast paths use LAG helpers when bridge members are bond/team masters.

## Risks
- Error unwinds around notifier/workqueue setup are delicate: `prestera_switchdev_handler_init()` destroys `swdev_wq` on failure, and the caller also destroys it on the shared error path.
- VLAN filtering cannot be changed after bridge creation; callers attempting dynamic bridge mode changes receive `-EINVAL`.
- Only one VLAN-aware bridge is supported, enforced by `bridge_8021q_exists`.
- MDB sync assumes `prestera_port_dev_lower_find()` succeeds before VLAN membership checks in some paths; missing lower ports can lead to null-pointer risks if unexpected device shapes arrive.
- Several multicast/MDB update paths use `WARN_ON()` around failed sync instead of propagating errors to switchdev.
- Async FDB work copies notifier data and device references; missed frees or missing `dev_put()` would leak, so this path is sensitive to future edits.

## Test and Build Signals
- Build must include switchdev, bridge, Prestera FDB/MDB/flood-domain, VLAN, and LAG symbols.
- Runtime bridge tests should cover VLAN-unaware join/leave, VLAN-aware join/leave, port flags, locked ports, STP transitions, PVID/untagged VLAN updates, and ageing bounds.
- FDB tests should cover user static add/delete, hardware learned/aged events, LAG member FDB programming, and offload notification.
- MDB tests should cover multicast enable/disable, mrouter toggles, VLAN-scoped MDB membership, and cleanup on port/VLAN removal.
- Teardown should leave no bridge list, port VLAN, or MDB leaks and no pending `swdev_wq` work.
