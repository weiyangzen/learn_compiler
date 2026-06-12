# Research: sources/linux/net/ipv4/devinet.c

## Purpose

`devinet.c` implements IPv4 per-device state and interface address management. It owns `struct in_device` lifecycle for netdevices, IPv4 address add/delete/replace through rtnetlink and legacy ioctls, address lookup/hash tables, address lifetime expiry, address and validator notifier chains, multicast autojoin, `/proc/sys/net/ipv4/conf/*` sysctls, IPv4 netconf messages, rtnetlink AF_INET link attributes, and per-net initialization for IPv4 device configuration.

## Important APIs/Data Structures

- `ipv4_devconf` and `ipv4_devconf_dflt` provide compiled default IPv4 device configuration values.
- `ifa_ipv4_policy`, `inet_af_policy`, `inet_devconf_policy`, and `devconf_ipv4_policy` define netlink attribute validation for IPv4 addresses, AF link settings, and netconf requests.
- The per-net `net->ipv4.inet_addr_lst` hash maps local IPv4 addresses to `struct in_ifaddr` entries using `inet_addr_hash()`, `inet_hash_insert()`, and `inet_hash_remove()`.
- `__ip_dev_find()`, `inet_lookup_ifaddr_rcu()`, `inetdev_by_index()`, and `inet_ifa_byprefix()` provide lookup helpers for devices and interface addresses.
- `inetdev_init()` and `inetdev_destroy()` create and destroy `struct in_device` state, ARP neighbor parameters, multicast state, sysctl registration, and `dev->ip_ptr`.
- `__inet_insert_ifa()` and `__inet_del_ifa()` are the central address insertion/deletion routines with notifier, netlink, route, hash, secondary promotion, and lifetime side effects.
- `inet_rtm_newaddr()`, `inet_rtm_deladdr()`, and `devinet_ioctl()` are user-facing mutation paths.
- `check_lifetime()` and `set_ifa_lifetime()` implement finite preferred/valid lifetime handling.
- `inet_select_addr()` and `inet_confirm_addr()` select or validate local source addresses across devices, VRFs, and scopes.
- `inet_netconf_notify_devconf()`, `inet_netconf_get_devconf()`, and `inet_netconf_dump_devconf()` expose IPv4 device configuration state to rtnetlink.

## Control Flow

Global initialization in `devinet_init()` registers pernet operations, the netdevice notifier, AF_INET rtnl link ops, and IPv4 address/netconf rtnetlink handlers. Per-network-namespace initialization allocates the address hash, clones `all` and `default` device config templates, optionally inherits config from another namespace or `init_net`, registers sysctl entries, initializes the lifetime work item, and stores config pointers in `net->ipv4`.

Device lifecycle is driven by `inetdev_event()`. On `NETDEV_REGISTER` or a valid MTU re-enable, it creates `in_device` state. On `NETDEV_UP`, loopback gets the standard `127.0.0.1/8` address, multicast state is brought up, and gratuitous ARP may be sent. On MTU shrink below IPv4 minimum or unregister, it destroys IPv4 state and removes addresses. Rename events rewrite address labels and refresh sysctl paths.

Address creation from rtnetlink validates attributes, allocates and fills `struct in_ifaddr`, applies lifetimes and multicast autojoin, and calls `__inet_insert_ifa()`. Insert classifies secondaries, runs validator notifiers, links the address in primary/secondary order, hashes it by local address, schedules lifetime checks, sends `RTM_NEWADDR`, and notifies `inetaddr_chain`. Deletion finds a matching address, optionally leaves multicast groups, and calls `__inet_del_ifa()`, which removes or promotes secondaries, updates FIB routes through address notifiers and direct `fib_del_ifaddr()` calls during promotion, sends `RTM_DELADDR`, and frees the address when requested.

Legacy ioctl flow uses `devinet_ioctl()` to get/set address, broadcast, peer destination, netmask, and flags. It supports alias labels with colon syntax and mutates the same `in_ifaddr` structures under RTNL. Lifetime work scans the address hash under RCU, then takes RTNL only when expiry or deprecation changes are needed.

## Dependencies

The file depends on netdevice, RTNL, RCU, IPv4 address and route helpers, ARP/neighbour state, IGMP multicast helpers, rtnetlink/netlink policy helpers, sysctl, network namespaces, l3mdev/VRF source address selection, and FIB integration through `fib_add_ifaddr()`, `fib_del_ifaddr()`, and `fib_modify_prefix_metric()`.

## Integration Points

`fib_frontend.c` registers an inetaddr notifier and reacts to `NETDEV_UP`/`NETDEV_DOWN` address events by adding or deleting local/prefix/broadcast routes. ARP and multicast subsystems are updated during device up/down, address autojoin, and gratuitous ARP notification. Rtnetlink consumers use `RTM_NEWADDR`, `RTM_DELADDR`, `RTM_GETADDR`, `RTM_GETNETCONF`, and `RTM_GETMULTICAST`. Sysctl consumers use `net/ipv4/conf/{all,default,<dev>}` plus `net/ipv4/ip_forward`. Other kernel code uses exported address selection and notifier registration APIs.

## Risks

Address lifetime and deletion paths are race-sensitive because lookups run under RCU while mutations require RTNL. Secondary promotion must preserve route semantics and notifier ordering, especially when primaries share prefixes and preferred source addresses. Sysctl changes can require route cache flushes, LRO disablement, netconf notifications, and propagation from default config to devices that have not overridden a setting. `dev->ip_ptr` is assigned last during initialization because packet receive can begin as soon as it is visible. Label rename and legacy alias behavior must remain compatible with old ioctl userspace.

## Test/Build Signals

Build signals include IPv4, rtnetlink, sysctl, multicast, and network namespace configurations. Runtime signals include `ip addr add/del/replace`, address lifetimes and deprecation, secondary address promotion, `IFA_F_MCAUTOJOIN`, route updates after address operations, legacy `SIOCSIFADDR`/`SIOCGIFADDR` ioctls, loopback initialization, device register/up/down/unregister/rename/MTU-change events, `/proc/sys/net/ipv4/conf/*` changes, netconf dumps/notifications, and net namespace create/destroy cycles.
