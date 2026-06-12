# Research: sources/linux/net/bridge/br.c

## Purpose
`br.c` contains generic Linux bridge module glue. It handles bridge-wide notifier registration, netdevice and switchdev event dispatch, boolean option management, per-network namespace teardown, STP protocol registration, and module init/exit sequencing.

## Important APIs and Data Structures
`br_device_notifier`, `br_switchdev_notifier`, and `br_switchdev_blocking_notifier` connect bridge code to netdevice and switchdev event chains.

`br_boolopt_toggle()`, `br_boolopt_get()`, `br_boolopt_multi_toggle()`, and `br_boolopt_multi_get()` translate user-facing bridge boolean option IDs into internal `net_bridge_opts` bits or feature-specific setter calls. `br_opt_toggle()` is the lower-level internal option bit mutator.

`br_net_ops` provides per-net namespace cleanup through `br_net_exit_rtnl()`. `br_stp_proto` registers bridge STP receive handling with the LLC/STP layer.

`br_init()` and `br_deinit()` are the module lifecycle functions.

## Control Flow
`br_device_event()` first handles events on bridge master devices, including VLAN bridge events and sysfs registration. It then handles VLAN uppers over bridge masters and events on enslaved bridge ports. Port events update MTU, MAC/FDB state, carrier/STP state, feature recomputation, sysfs names, port deletion, VLAN port state, and bridge link notifications.

`br_switchdev_event()` handles atomic switchdev FDB notifications by adding, deleting, marking offloaded, or flushing learned bridge FDB entries. `br_switchdev_blocking_event()` handles blocking switchdev port offload, unoffload, and replay operations under RTNL.

`br_init()` registers STP first, initializes the global FDB subsystem, registers pernet cleanup, initializes bridge netfilter core glue, registers netdevice and switchdev notifiers, initializes netlink, and installs the legacy ioctl stub. Error paths unwind in reverse order. `br_deinit()` unregisters these hooks, waits for RCU callbacks, and tears down netfilter/FDB state.

## Dependencies
The file depends on netdevice notifier infrastructure, VLAN bridge helpers, bridge FDB/STP/netlink/netfilter internals, switchdev, LLC/STP registration, RTNL locking, and RCU cleanup.

Feature-specific option toggles call into multicast, MST, and FDB helpers, so disabled-feature stubs or conditional builds must provide compatible symbols.

## Integration Points
This file is the bridge module entry point through `module_init()` and `module_exit()`. It integrates with netdevice lifecycle events, switchdev hardware offload notifications, bridge netlink initialization, old bridge ioctl handling, per-net namespace destruction, and STP packet reception.

Bridge port and device implementation files depend on the lifecycle established here; for example, port deletion may be triggered by `NETDEV_UNREGISTER`, and feature changes can call back into bridge device operations.

## Risks
Notifier ordering and unwind order are critical. Missing cleanup can leave callbacks registered after bridge data is freed, while premature teardown can break in-flight RCU readers. Device events are broad and can arrive for masters, ports, VLAN devices, and unrelated devices, so filtering must remain precise.

Boolean option multi-toggle is not transactional; if one option fails after earlier options changed, callers may observe a partial update. Switchdev FDB notifications also rely on correct RTNL/RCU context and port lookup.

## Test and Build Signals
Bridge module load/unload, namespace deletion with active bridges, port add/remove, device rename, MAC/MTU changes, carrier transitions, switchdev offload events, and boolean netlink option toggles are primary runtime signals. Build coverage should include optional multicast, MST/VLAN, switchdev, and netfilter configurations.
