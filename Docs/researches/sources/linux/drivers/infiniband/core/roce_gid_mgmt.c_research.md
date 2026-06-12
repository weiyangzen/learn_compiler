# Research: sources/linux/drivers/infiniband/core/roce_gid_mgmt.c

## Purpose

`roce_gid_mgmt.c` maintains RoCE GID cache entries derived from Ethernet netdevices and their IPv4/IPv6 addresses. It reacts to netdevice topology, address changes, VLANs, and bonding events, then schedules ordered work to add or delete default and IP-based GIDs on matching RDMA ports.

## Important APIs/Data Structures

- `roce_gid_type_mask_support()` returns supported GID type bits for an RDMA port, mapping RoCE Ethernet and UDP encapsulation capabilities to `IB_GID_TYPE_*`.
- `struct update_gid_event_work` carries address add/delete events to the workqueue.
- `struct netdev_event_work_cmd` and `struct netdev_event_work` describe deferred netdevice event operations.
- Filters such as `is_eth_port_of_netdev_filter()`, `is_ndev_for_default_gid_filter()`, and `upper_device_filter()` decide which RDMA ports/netdevs are affected.
- `rdma_roce_rescan_device()`, `rdma_roce_rescan_port()`, and `roce_del_all_netdev_gids()` are exported integration helpers.
- `roce_gid_mgmt_init()` and `roce_gid_mgmt_cleanup()` register/unregister netdevice and IP address notifiers.

## Control Flow

Address notifier callbacks convert IPv4 or IPv6 addresses to RDMA GIDs, hold the netdevice, and queue `update_gid_event_work`. The work handler enumerates all RoCE netdevices matching the event netdevice and calls `update_gid()` to add or delete cache entries for each supported GID type.

Netdevice events build small command arrays. Register/up events delete stale inactive-bond defaults, add default GIDs, and add IP GIDs. Unregister and address-change events delete affected entries. Upper-device and bonding failover events adjust lower/upper IP GIDs and default GIDs to keep bond masters and active slaves correct. All netdevice work is serialized through `gid_cache_wq`.

Full rescans lock net namespaces and rtnl, enumerate every netdevice, then add default and IP GIDs that pass the filters for each RDMA port.

## Dependencies

- RDMA cache helpers such as `ib_cache_gid_add()`, `ib_cache_gid_del()`, `ib_cache_gid_set_default_gid()`, and `ib_cache_gid_del_all_netdev_gids()`.
- RDMA netdevice enumeration helpers `ib_enum_roce_netdev()` and `ib_enum_all_roce_netdevs()`.
- Linux netdevice, IPv4, IPv6, VLAN, bonding, RCU, rtnl, and workqueue APIs.
- Address conversion through `rdma_ip2gid()` and capability checks from `core_priv.h`.

## Integration Points

The file links network-stack events to RDMA GID cache state. RDMA devices call rescan helpers during device/port setup, while the notifier path keeps GID tables current as users create bonds/VLANs, add or remove IP addresses, or change link state. Sysfs and path resolution consume the GID cache populated here.

## Risks

- Netdevice reference ownership is delicate: queued work holds devices with `dev_hold()` and must release every command reference.
- Bonding logic must distinguish active, inactive, and not-applicable slave states; mistakes can expose stale default GIDs.
- Some enumeration allocates small temporary lists under atomic context and skips entries on allocation failure, which can leave partial GID population until a later rescan.
- Cleanup order must unregister notifiers and destroy the workqueue so no work references freed RDMA or netdevice state.
- IPv6 handling is conditional on `CONFIG_IPV6`; mixed deployments need both notifier paths tested.

## Test/Build Signals

- Build signals include notifier registration and exported helper linkage.
- Runtime signals include correct `gid_attrs/ndevs` and `gid_attrs/types` sysfs output after adding/removing IPv4 and IPv6 addresses.
- Bonding tests should cover link, unlink, active-slave failover, and VLAN-on-bond cases.
- Cleanup tests should unload/remove devices with pending address events and verify no use-after-free warnings.
