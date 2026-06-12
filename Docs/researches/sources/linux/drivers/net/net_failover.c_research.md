# Research: sources/linux/drivers/net/net_failover.c

## Purpose
Generic active-backup failover netdevice used by paravirtual drivers. It creates an upper `net_failover` interface over a standby paravirtual netdev and an optional primary PCI VF so traffic prefers the VF but can fall back during migration or VF removal.

## Important APIs/Data Structures
`struct net_failover_info` is the upper netdev private area used for RCU pointers to primary and standby devices, saved stats, and a stats lock. The exported lifecycle APIs are `net_failover_create()` and `net_failover_destroy()`. The file defines upper `net_device_ops`, ethtool ops, an RX handler, and `struct failover_ops` callbacks for slave registration, unregister, link change, name change, and frame handling.

## Control Flow
`net_failover_create()` allocates a multi-queue Ethernet upper device, copies address and MTU limits from standby, configures features and ethtool/netdev ops, registers the netdevice, then registers it with the generic failover core. Opening the upper opens primary and standby slaves and starts queues if either is ready. TX first tries a running/carrier primary, then standby, otherwise drops. Slave registration validates primary/standby slot availability, restricts primary devices to PCI-backed devices, aligns MTU, opens the slave if needed, syncs addresses/VLANs, stores the slave pointer, snapshots stats, computes features, and emits `NETDEV_JOIN`. Unregister reverses VLAN/address state, closes the slave, preserves folded stats, clears RCU pointers, and recomputes features.

## Dependencies
The driver depends on netdevice core, generic failover infrastructure, RCU/RTNL rules, VLAN APIs, ethtool, PCI device identification, qdisc queue mapping, and Ethernet address validation.

## Integration Points
Paravirtual drivers call `net_failover_create()` for their standby interface and later `net_failover_destroy()`. The generic failover module matches direct-attached VFs with the same MAC and invokes this file's slave callbacks. RX handlers rewrite received packets from lower devices to the upper interface, except standby traffic is ignored when a primary is present.

## Risks
Correct behavior depends on RTNL/RCU access discipline and synchronized lower-device state. Primary detection is intentionally coarse, requiring a PCI parent rather than proving VF identity. MTU or VLAN setup failures need rollback across lower devices. Stats folding filters negative deltas and handles 32-bit counters, but lower-device resets can still obscure exact accounting.

## Test/Build Signals
Build signals include exported create/destroy APIs and use by paravirtual network drivers. Runtime signals include a registered upper `net_failover` device, logs for primary or standby slave registration/unregistration, upper carrier following lower readiness, TX preference for primary over standby, VLAN/MTU propagation to slaves, and folded stats surviving slave removal.
