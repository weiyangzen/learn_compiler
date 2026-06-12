# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_switchdev.h

## Purpose
`prestera_switchdev.h` declares the Prestera switchdev integration entry points. It exposes switchdev lifecycle and bridge-port join/leave operations to the rest of the Prestera driver while keeping bridge, VLAN, FDB, and MDB internals private.

## Important APIs and Data Structures
- `prestera_switchdev_init(struct prestera_switch *sw)` initializes switchdev state, notifiers, FDB event handling, and default ageing.
- `prestera_switchdev_fini(struct prestera_switch *sw)` unregisters switchdev/FDB handling and frees state.
- `prestera_bridge_port_join(struct net_device *br_dev, struct prestera_port *port, struct netlink_ext_ack *extack)` offloads a Prestera port into a Linux bridge.
- `prestera_bridge_port_leave(struct net_device *br_dev, struct prestera_port *port)` removes that offload.
- The header relies on forward-visible Prestera and networking types from including compilation units; it does not define private switchdev structures.

## Control Flow
The expected order is switch-level initialization during device bring-up, join/leave calls as ports are enslaved to or removed from bridge masters, and switch-level finalization during device teardown after memberships are gone.

## Dependencies
- Implemented by `prestera_switchdev.c`.
- Consumers must have declarations for `struct prestera_switch`, `struct prestera_port`, `struct net_device`, and `struct netlink_ext_ack`.
- Runtime behavior depends on Linux switchdev and bridge infrastructure plus Prestera hardware offload calls.

## Integration Points
- Prestera netdevice/upper-device handling code uses the bridge join/leave declarations to react to Linux bridge topology changes.
- Switch initialization includes this API to register switchdev notifiers before bridge offload events are expected.
- Extack is passed through join so switchdev can explain offload failures to userspace.

## Risks
- The header does not document serialization; callers need to follow the netdev/RTNL context expected by the implementation.
- Join failure semantics include partial bridge object creation and cleanup in the implementation, so callers should not retry blindly without respecting returned errors.
- No helper is exposed to query existing bridge state; ownership remains internal.

## Test and Build Signals
- Compile users should link against `prestera_switchdev.c` without needing private bridge structures.
- Bridge enslavement tests should verify join errors are reported through extack where available.
- Teardown tests should call `prestera_switchdev_fini()` only after all ports have left bridge offload state.
