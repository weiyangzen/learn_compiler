# Research: sources/linux/net/core/failover.c

## Purpose
`failover.c` implements generic netdevice failover infrastructure for pairing a failover master with Ethernet slave devices that share the same permanent MAC address. It supports accelerated datapath and VF live migration use cases by registering slaves, linking them to a master, and forwarding lifecycle/link/name events to failover-specific callbacks.

## Important APIs/data structures
- Global `failover_list` and `failover_lock` track registered failover instances.
- `failover_get_bymac()` locates a failover master by permanent MAC and returns its `failover_ops`.
- Slave lifecycle helpers include `failover_slave_register()`, exported `failover_slave_unregister()`, `failover_slave_link_change()`, and `failover_slave_name_change()`.
- Public master APIs are `failover_register()` and `failover_unregister()`.
- `struct failover_ops` callbacks supply slave pre/post register, unregister, link-change, name-change, and RX handler behavior.

## Control flow
When a netdevice notifier reports slave registration, the code ignores non-Ethernet and failover master devices, finds a matching failover master by permanent MAC, calls optional pre-register, installs an RX handler, links the slave as an upper/lower relation with active-backup LAG info, sets slave private flags, then calls optional final register. Any failure unwinds link and RX handler state.

Unregister reverses those steps: optional pre-unregister, unregister RX handler, unlink upper device, clear private flags, and call optional unregister. Link/name events are forwarded only for failover slaves whose master is running. Master registration allocates a failover object, stores ops and a held master device reference, marks the master `IFF_FAILOVER`, adds it to the global list, and scans existing devices for matching slaves.

## Dependencies
The file depends on modules, Ethernet helpers, ARP hardware type constants, RTNL, VLAN/LAG upper-device helpers, netdev locks, and `net/failover.h`. Notifier callbacks assume RTNL for event processing and use RCU dereference for stored master/ops pointers.

## Integration points
It registers a netdevice notifier at module init and integrates with `netdev_rx_handler_register()`, `netdev_master_upper_dev_link()`, `netdev_upper_dev_unlink()`, and failover-specific drivers that provide `struct failover_ops`. It marks devices with `IFF_FAILOVER` and `IFF_FAILOVER_SLAVE`.

## Risks
Slave matching is based on permanent MAC address, so duplicate MACs in a namespace can affect association. The global list is protected by a spinlock, while individual lifecycle operations require RTNL. Error unwinds must keep RX handler, upper links, private flags, and driver callbacks consistent. Master unregister removes list membership and device refs but relies on callers to have already handled slaves appropriately.

## Test/build signals
The file builds as a GPL v2 module with `module_init(failover_init)` and `module_exit(failover_exit)`. It exports failover register/unregister APIs and slave unregister. There are no direct tests in the listed subset.
