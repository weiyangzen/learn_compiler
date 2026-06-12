# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_main.c

## Purpose

This file is the core Prestera switch and netdev lifecycle implementation. It creates and destroys ports, wires netdev operations, phylink/PCS support, stats polling, TC setup, LAG handling, bridge/LAG notifier handling, multicast flood-domain helpers, subsystem initialization/teardown, and exported device registration functions used by the PCI transport.

## Important APIs and Data Structures

- Exported device lifecycle: `prestera_device_register()` and `prestera_device_unregister()`.
- Workqueue helpers: `prestera_queue_work()`, `prestera_queue_delayed_work()`, and `prestera_queue_drain()`.
- Port configuration helpers: `prestera_port_cfg_mac_read()`, `prestera_port_cfg_mac_write()`, `prestera_port_autoneg_set()`, learning/flooding/bridge-lock/PVID setters, and MAC validation.
- Port lookup helpers: `prestera_port_find_by_hwid()`, `prestera_find_port()`, `prestera_switch_get()`, `prestera_port_dev_lower_find()`, and `prestera_netdev_check()`.
- Netdev operations: open, stop, transmit, setup TC, change MTU, get stats64, and set MAC address.
- Phylink integration uses `prestera_mac_ops`, `prestera_pcs_ops`, `struct phylink_pcs`, and per-port `phy_config`.
- LAG helpers manage `struct prestera_lag`, member add/delete, member state enable/disable, and ID allocation.
- Flood-domain/MDB helpers create/destroy multicast database entries and manage flood-domain ports.
- `prestera_switch_init()` and `prestera_switch_fini()` sequence subsystem startup/shutdown.

## Control Flow

Module init allocates a general Prestera workqueue and an ordered workqueue. The PCI transport calls `prestera_device_register()`, which allocates a devlink-backed switch, stores it in `dev->priv`, and invokes `prestera_switch_init()`.

Switch initialization starts with firmware switch init and base MAC programming, then registers netdevice notifiers and initializes router, switchdev, RX/TX, hardware event handling, counters, ACL, SPAN, devlink traps, LAG state, and ports. Only after ports are created does it register devlink. Error handling unwinds initialized subsystems in reverse order.

Port creation allocates an Ethernet netdev with private `struct prestera_port`, queries firmware port identity, registers the devlink port, configures netdev features and ops, sets MTU and MAC address, reads capabilities, initializes MAC/PHY configuration, initializes RX/TX port state, starts delayed stats work, adds the port to the switch list, registers the netdev, and binds SFP/phylink if device tree describes the front-panel port.

Open/close starts and stops phylink when present. Otherwise it enables/disables SFP MAC admin state or firmware PHY admin state for integrated transceivers. Link events arrive through the hardware event handler, update cached MAC state, notify phylink or carrier state, and start/stop stats polling.

Netdevice notifier handling validates upper-device changes, supports bridge and LAG masters, rejects unsupported stacking, adds/removes bridge ports, adds/removes LAG members, and propagates LAG lower state into hardware member enablement.

Switch teardown unregisters devlink, destroys ports, tears down LAG/traps/span/ACL/counters/events/RXTX/switchdev/router/notifiers/hardware, and releases the device tree node.

## Dependencies

This file depends on Linux netdevice, module, workqueue, device tree, VLAN, LAG, bridge, and phylink APIs. Prestera dependencies include hardware APIs, ACL, flow, SPAN, RX/TX, devlink, ethtool, counter, switchdev, and router subsystems. It expects the lower `struct prestera_device` to be initialized by a transport driver such as `prestera_pci.c`.

## Integration Points

- PCI probe/remove call `prestera_device_register()` and `prestera_device_unregister()`.
- Netdev operations integrate with kernel networking, ethtool, TC, and transmit path.
- Hardware events from `prestera_hw.c` update link/carrier and stats polling.
- Switchdev and router subsystems are initialized here and receive netdevice events through registered notifiers.
- Devlink port registration and ethtool ops are attached during port creation.
- LAG and bridge integration use helper calls into switchdev and hardware LAG APIs.

## Risks

- Port creation checks `port->caps.transceiver` before `prestera_hw_port_cap_get()` populates `port->caps`; the initial carrier-off decision therefore depends on zero-initialized private memory.
- LAG creation uses a local `lag` pointer initialized to `NULL`, then checks only pointer truth after the loop; if all entries have a device, the loop leaves `lag` pointing at the last entry and can reuse an occupied LAG slot.
- `prestera_port_pvid_set()` sets `port->pvid = vid` even if `prestera_hw_port_accept_frm_type()` fails after trying to roll back firmware PVID.
- `prestera_port_destroy()` does not call `prestera_port_sfp_unbind()` in the normal destroy path, while error unwind does call it for partially created ports.
- Netdev upper/lower validation is topology-sensitive; unsupported VLAN-on-LAG and upper stacking cases return extack errors.
- Stats polling depends on link events to start/stop delayed work and reports cached counters.

## Test and Build Signals

- Build signal is successful module compilation and exported symbols resolving for the PCI transport.
- Probe/remove tests should validate full switch init and reverse teardown without leaks or WARNs.
- Netdev tests should cover open/close, carrier changes, MTU changes, MAC address validation, transmit, stats64, ethtool ops, and TC block setup.
- Topology tests should cover bridge join/leave, LAG add/delete, lower-state changes, VLAN restrictions, and bridge-over-LAG interactions.
- Phylink tests should cover SFP ports described by device tree and integrated transceiver ports without phylink.
