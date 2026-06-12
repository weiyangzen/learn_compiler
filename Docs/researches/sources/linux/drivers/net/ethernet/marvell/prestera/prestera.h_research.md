# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera.h

## Purpose
`prestera.h` is the central public header for the Prestera switch driver. It defines switch, port, device, event, FDB, LAG, flood-domain, router, and firmware-facing data structures plus core driver helper prototypes.

## Important APIs/Data Structures
Important structures include `prestera_switch`, `prestera_device`, `prestera_port`, `prestera_port_stats`, `prestera_lag`, `prestera_iface`, `prestera_event`, `prestera_port_event`, `prestera_fdb_event`, `prestera_router`, and flood-domain/MDB structures. It declares registration, port lookup/configuration, router init/fini, workqueue helpers, bridge/VLAN/flood controls, LAG helpers, MDB/flood-domain lifecycle, and MMIO helpers `prestera_read()`/`prestera_write()`.

## Control Flow
The header itself only provides declarations and inline MMIO accessors. Runtime flow is organized around `prestera_device_register()` attaching a transport device to the switch core, event callbacks carrying firmware notifications upward, and subsystem init functions attaching ACL, router, rxtx, switchdev, devlink, and counter state to `prestera_switch`.

## Dependencies
It depends on kernel notifier, SKB, workqueue, phylink, devlink, Ethernet UAPI, list, rhashtable, and device-tree types through included or consuming files.

## Integration Points
`prestera_acl.c` and `prestera_counter.c` attach state through `sw->acl` and `sw->counter`. Hardware/transport code calls `prestera_device` callbacks for firmware messages and packets. Port and switchdev code use the shared port, LAG, flood-domain, and FDB structures. Devlink and phylink state is embedded in port/switch structures.

## Risks
This header is a broad coupling point; structure changes can affect many Prestera objects. `prestera_device` callback contracts must keep firmware message sizing and wait semantics correct. Embedded locks and lists require consistent lifecycle ordering across subsystems.

## Test/Build Signals
Build signals are all Prestera objects compiling with this shared type contract. Runtime signals include successful device registration, port discovery, event handling, phylink/devlink setup, switchdev operations, router initialization, and clean unregister.
