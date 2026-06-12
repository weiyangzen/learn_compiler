# Research: sources/linux/drivers/net/dsa/mv88e6xxx/switchdev.c

## Purpose

This file bridges mv88e6xxx ATU miss violations into Linux switchdev notifications. It finds the VLAN associated with a FID and reports a locked FDB entry to the bridge for locked-port learning behavior.

## Important APIs and Data Structures

- `struct mv88e6xxx_fid_search_ctx` carries a target FID and discovered VID during VTU walking.
- `mv88e6xxx_handle_miss_violation()` is the exported entry point.
- `__mv88e6xxx_find_vid()` is the VTU walk callback that stops when an entry FID matches.
- `struct switchdev_notifier_fdb_info` is populated with the source MAC, locked flag, and resolved VID.

## Control Flow

The handler calls `mv88e6xxx_find_vid()` to lock the register interface, walk VTU entries, and resolve a FID to a VID. It then maps the DSA port to a bridge port under RTNL. If the port is bridged, it calls `call_switchdev_notifiers(SWITCHDEV_FDB_ADD_TO_BRIDGE, ...)` to tell the bridge about the locked FDB entry.

## Dependencies

The file depends on `<net/switchdev.h>`, `chip.h`, `global1.h`, and `switchdev.h`. It uses VTU walking, mv88e6xxx register lock helpers, DSA port conversion helpers, RTNL locking, and switchdev notifier APIs.

## Integration Points

ATU violation handling elsewhere in the mv88e6xxx driver calls `mv88e6xxx_handle_miss_violation()` when a locked-port miss occurs. The Linux bridge consumes the switchdev notification and can install or report the locked FDB entry.

## Risks

If no VTU entry maps the FID to a VID, the handler returns `-ENOENT` and no notification is emitted. If the DSA port is not attached to a bridge port, it returns `-ENODEV`. Correct locking matters: VTU access is under mv88e6xxx register lock, while bridge-port lookup and notifier emission occur under RTNL.

## Test and Build Signals

Build requires switchdev and DSA symbols. Runtime validation includes locked bridge port tests that trigger ATU miss violations and verify that locked FDB notifications reach the bridge with the expected VID and MAC address.
