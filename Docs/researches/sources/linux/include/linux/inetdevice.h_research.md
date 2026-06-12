# Research: sources/linux/include/linux/inetdevice.h

## Purpose
Defines IPv4 per-device configuration, address records, and helper APIs for `struct net_device` IPv4 state.

## Important APIs/Data Structures
Important structures include `struct ipv4_devconf`, `struct in_device`, `struct in_ifaddr`, and `struct in_validator_info`. Macros read/merge device and namespace configuration (`IN_DEV_*`), while functions register notifiers, find devices/addresses, iterate address lists, manage references, and notify netconf changes.

Structures: `struct ipv4_devconf`, `struct in_device`, `struct in_ifaddr`, `struct in_validator_info`, `struct net_device`.
Representative macros/constants: `MC_HASH_SZ_LOG`, `IPV4_DEVCONF`, `IPV4_DEVCONF_RO`, `IPV4_DEVCONF_ALL`, `IPV4_DEVCONF_ALL_RO`, `IN_DEV_CONF_GET`, `IN_DEV_CONF_SET`, `IN_DEV_ANDCONF`, `IN_DEV_NET_ORCONF`, `IN_DEV_ORCONF`, `IN_DEV_MAXCONF`, `IN_DEV_FORWARD`, `IN_DEV_MFORWARD`, `IN_DEV_BFORWARD`, `IN_DEV_RPFILTER`, `IN_DEV_SRC_VMARK`, `IN_DEV_SOURCE_ROUTE`, `IN_DEV_ACCEPT_LOCAL`.
Representative prototypes/inlines: `DECLARE_BITMAP(state, IPV4_DEVCONF_MAX);`; `return READ_ONCE(in_dev->cnf.data[index]);`; `set_bit(index, in_dev->cnf.state);`; `WRITE_ONCE(in_dev->cnf.data[index], val);`; `bitmap_fill(in_dev->cnf.state, IPV4_DEVCONF_MAX);`; `int register_inetaddr_notifier(struct notifier_block *nb);`; `int unregister_inetaddr_notifier(struct notifier_block *nb);`; `int register_inetaddr_validator_notifier(struct notifier_block *nb);`; `int unregister_inetaddr_validator_notifier(struct notifier_block *nb);`; `return __ip_dev_find(net, addr, true);`.

## Control Flow
IPv4 device setup attaches `in_device` to a netdev, configures devconf values, manages address lists under RCU/RTNL, and notifies listeners when addresses or config change.

## Dependencies
- Direct includes: `linux/bitmap.h`, `linux/if.h`, `linux/ip.h`, `linux/netdevice.h`, `linux/rcupdate.h`, `linux/timer.h`, `linux/sysctl.h`, `linux/rtnetlink.h`, `linux/refcount.h`.
- Configuration gates observed: `CONFIG_INET`.

## Integration Points
Interacts with net namespaces, netdevices, neighbour/ARP parameters, proc/sysctl devconf, notifier chains, and IPv4 routing/address selection.

## Risks
Many helpers require either RCU or RTNL protection. Confusing `__in_dev_get_rcu()`, `in_dev_get()`, and `in_dev_put()` can create lifetime bugs.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
