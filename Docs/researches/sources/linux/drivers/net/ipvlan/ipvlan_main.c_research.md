# Research: sources/linux/drivers/net/ipvlan/ipvlan_main.c

## Purpose

`ipvlan_main.c` provides the ipvlan netdevice implementation, rtnetlink link operations, address-notifier integration, master-device notifier handling, and module lifecycle. It owns device creation/deletion and delegates packet fast paths to `ipvlan_core.c` and L3S hooks to `ipvlan_l3s.c`.

## Important APIs/data structures

- Netdevice operations: `ipvlan_netdev_ops` implements init/uninit, open/stop, start_xmit, feature fixing, multicast filter updates, VLAN filter forwarding, stats, and iflink reporting.
- Link operations: `ipvlan_link_ops` and `ipvlan_link_register()` expose `kind = "ipvlan"` and common rtnetlink attributes `IFLA_IPVLAN_MODE` and `IFLA_IPVLAN_FLAGS`.
- Port lifecycle: `ipvlan_port_create()` allocates `struct ipvl_port`, initializes address hashes, backlog work, IDA, and RX handler; `ipvlan_port_destroy()` unregisters and frees it.
- Device lifecycle: `ipvlan_link_new()`, `ipvlan_link_delete()`, and `ipvlan_link_setup()` manage slave devices and upper/lower links.
- Address tracking: IPv4 and IPv6 notifier blocks call `ipvlan_add_addr*()`, `ipvlan_del_addr*()`, and validator callbacks to keep the per-port hash unique.
- Master notifier: `ipvlan_device_event()` propagates carrier/features/MTU/address events and tears down slaves when the master unregisters.

## Control flow

New ipvlan links require `IFLA_LINK`; if the requested lower device is another ipvlan/ipvtap, creation resolves the real physical device. Non-ethernet and loopback masters are rejected, and devices with an incompatible RX handler are busy. `register_netdevice()` calls `ipvlan_init()`, which allocates per-CPU stats and creates the shared port if needed. After registration, the link gets a unique `dev_id`, is linked as an upper device, has port mode/flags applied, and is inserted into `port->ipvlans`.

Open sets `IFF_NOARP` for L3/L3S modes and publishes configured addresses into the hash. Stop unsyncs unicast/multicast filters from the physical device and removes addresses from the hash. TX is counted around `ipvlan_queue_xmit()`. Stats aggregate per-CPU counters and core `tx_errors`.

Address notifier flow adds an address on `NETDEV_UP` and removes it on `NETDEV_DOWN`; validator notifiers reject duplicate IPv4/IPv6 addresses across ipvlan devices on the same port before assignment. Master-device events keep stacked carrier/features/MTU state synchronized and delete all slaves when the master unregisters.

## Dependencies

This file depends on `ipvlan.h`, `ipvlan_core.c` for packet/address helpers, and `ipvlan_l3s.c` for L3S mode registration. It uses RTNL link registration, netdevice notifier chains, inet address notifier chains, netdev upper/lower linking, per-CPU stats, IDA allocation, ethtool, VLAN filter helpers, and feature inheritance from the lower device.

## Integration points

- Exports `ipvlan_link_new()`, `ipvlan_link_delete()`, `ipvlan_link_setup()`, and `ipvlan_link_register()` for `ipvtap.c`.
- Registers `MODULE_ALIAS_RTNL_LINK("ipvlan")` for rtnetlink creation.
- Installs `ipvlan_handle_frame()` from `ipvlan_core.c` as the lower device RX handler.
- Calls `ipvlan_l3s_register()`, `ipvlan_l3s_unregister()`, and `ipvlan_migrate_l3s_hook()` for L3S mode.
- Shares lower-device features, MTU, MAC address, and carrier state with the slave devices.

## Risks

- Device creation has multiple rollback paths after registration, ID allocation, upper-device linking, and mode setup; incomplete cleanup can leak IDs, ports, or upper links.
- Port mode and flags are shared per master, so changing one ipvlan affects all siblings. Users must configure sibling links consistently.
- Address hash uniqueness depends on notifier ordering and `addrs_lock`; duplicate address acceptance would misroute traffic.
- L3/L3S mode toggles `IFF_NOARP`; failures while changing flags must roll back already-updated devices.
- Master netns moves and unregister events must not race with L3S hook references or slave deletion.

## Test/build signals

- Build coverage includes `CONFIG_IPVLAN`, optional IPv6 address notifier paths, and optional L3S support.
- Runtime tests should cover `ip link add ... type ipvlan mode l2/l3/l3s`, flag changes, duplicate address rejection, address add/delete, master unregister, master MTU changes, feature changes, and nested ipvlan creation.
- Stats and ethtool checks should confirm feature inheritance and per-CPU counter aggregation.
- Failure-injection useful areas include IDA allocation, upper-device link failure, mode-change failure, and RX handler busy lower devices.
