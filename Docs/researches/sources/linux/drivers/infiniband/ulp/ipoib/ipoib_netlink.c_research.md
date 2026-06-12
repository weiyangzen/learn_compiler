# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_netlink.c

## Purpose
`ipoib_netlink.c` implements rtnetlink support for IPOIB devices. It registers the `ipoib` link kind, exposes P_Key/mode/umcast attributes, creates and deletes child IPOIB links through RTNL, and supports changing connected/datagram mode and userspace multicast policy through netlink.

## Important APIs and Data Structures
The key object is `ipoib_link_ops`, a `struct rtnl_link_ops` with `.kind = "ipoib"`, private size `sizeof(struct ipoib_dev_priv)`, setup callback `ipoib_setup_common`, and new/delete/change/fill/size callbacks. The netlink attribute policy accepts `IFLA_IPOIB_PKEY`, `IFLA_IPOIB_MODE`, and `IFLA_IPOIB_UMCAST` as `NLA_U16`. Exported functions are `ipoib_get_link_ops()`, `ipoib_netlink_init()`, and `ipoib_netlink_fini()`.

## Control Flow
`ipoib_netlink_init()` registers the link ops and module exit unregisters them. Dumping link info calls `ipoib_fill_info()` to put current P_Key, connected-mode flag, and umcast flag into the skb. Changing a link calls `ipoib_changelink()`, which translates numeric mode constants to the same strings consumed by `ipoib_set_mode()` and applies `ipoib_set_umcast()` if requested. Creating a child requires `IFLA_LINK`, verifies the parent is an InfiniBand netdevice and not itself a child, initializes the provided netdevice via `ipoib_intf_init()`, adds it with `__ipoib_vlan_add(..., IPOIB_RTNL_CHILD)`, then applies optional changelink attributes. Deleting a child queues unregister through RTNL's provided list.

## Dependencies
The file depends on Linux netdevice and rtnetlink APIs, ARPHRD type checks, and IPOIB helpers from `ipoib.h`. It relies on `ipoib_main.c` for common setup, interface initialization, mode/umcast setters, and link ops retrieval, and on `ipoib_vlan.c` for `__ipoib_vlan_add()`.

## Integration Points
`ipoib_main.c` calls `ipoib_netlink_init()` and `ipoib_netlink_fini()` during module lifecycle. Child links created here share the VLAN/P_Key machinery but are marked `IPOIB_RTNL_CHILD`, which avoids legacy sysfs-only uniqueness limitations and proprietary sysfs entries. `MODULE_ALIAS_RTNL_LINK("ipoib")` lets userspace request the link kind by name.

## Risks
Parent validation checks only ARPHRD_INFINIBAND before `ipoib_priv(pdev)`, so it assumes callers target an IPOIB-compatible InfiniBand netdevice. `ipoib_changelink()` can invoke mode transitions that temporarily release rtnl inside `ipoib_set_mode()`. If changelink fails after child registration, the child is unregistered immediately. Duplicate P_Key behavior differs from legacy sysfs children by design.

## Test and Build Signals
Build requires rtnetlink constants for IPOIB attributes. Runtime checks include `ip link add link <parent> name <child> type ipoib pkey <pkey>`, `ip link set <dev> type ipoib mode connected|datagram umcast <0|1>`, `ip -d link show`, deletion of RTNL-created children, and rejection of child-of-child creation.
