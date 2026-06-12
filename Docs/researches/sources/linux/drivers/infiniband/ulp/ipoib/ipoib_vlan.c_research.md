# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_vlan.c

## Purpose
`ipoib_vlan.c` implements legacy sysfs-style P_Key child interface creation and deletion, plus the shared child-add helper used by rtnetlink-created IPOIB links. These children behave like VLAN-style subinterfaces over the same IB port but use a P_Key rather than an Ethernet VLAN ID.

## Important APIs and Data Structures
The shared API is `__ipoib_vlan_add()`, which registers an already initialized child netdevice under a parent `ipoib_dev_priv`. Public legacy APIs are `ipoib_vlan_add()` and `ipoib_vlan_delete()`. The file defines a read-only `parent` device attribute and `struct ipoib_vlan_delete_work` for deferred unregister. Child type constants (`IPOIB_LEGACY_CHILD`, `IPOIB_RTNL_CHILD`) come from `ipoib.h`.

## Control Flow
Legacy add verifies `CAP_NET_ADMIN`, takes rtnl with `rtnl_trylock()`, validates the parent registration state, builds an interface name as `<parent>.<pkey>`, allocates and initializes a child with `ipoib_intf_alloc()`, assigns IPOIB rtnl link ops, and calls `__ipoib_vlan_add()` as a legacy child. The shared add helper sets the private destructor, rejects invalid P_Key values, copies the multicast MTU, links the parent and child P_Key/type, enforces uniqueness for legacy children, registers the netdevice, and for legacy children creates mode, pkey, umcast, and parent sysfs attributes.

Legacy delete verifies permissions/rtnl, searches the parent's child list for a legacy child with the requested P_Key, removes it from the list, and queues work on the global IPOIB workqueue. The work function later takes rtnl and unregisters the child if still registered, avoiding sysfs/rtnl deadlock.

## Dependencies
The file depends on Linux capabilities, rtnl/netdevice registration, workqueues, sysfs device attributes, and IPOIB helpers from `ipoib.h`. It calls `ipoib_intf_alloc()`, `ipoib_intf_free()`, `ipoib_get_link_ops()`, `ipoib_cm_add_mode_attr()`, `ipoib_add_pkey_attr()`, and `ipoib_add_umcast_attr()`.

## Integration Points
`ipoib_main.c` exposes legacy sysfs attributes that call `ipoib_vlan_add()` and `ipoib_vlan_delete()`. `ipoib_netlink.c` calls `__ipoib_vlan_add()` for RTNL children, bypassing legacy uniqueness and sysfs attribute creation. Parent/child list handling integrates with open/stop propagation and parent removal in `ipoib_main.c`.

## Risks
Error paths around `register_netdevice()` are subtle because the netdev private destructor may or may not have run; the helper explicitly calls it on early failures. Legacy child deletion removes the child from the parent list before asynchronous unregister, so races with parent removal or duplicate deletion must tolerate already-unregistered devices. Legacy children cannot duplicate parent/legacy P_Keys, while RTNL children can, so behavior depends on creation path.

## Test and Build Signals
Runtime checks include creating/deleting legacy P_Key children with valid and invalid P_Keys, duplicate legacy P_Key rejection, child sysfs attributes, delete under sysfs without rtnl deadlock, RTNL child creation through `ipoib_netlink.c`, and parent removal with children present. Build coverage is part of IPOIB core.
