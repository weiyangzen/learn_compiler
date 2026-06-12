# Research: sources/linux/net/ipv4/fib_frontend.c

## Purpose

`fib_frontend.c` is the IPv4 FIB frontend. It manages route table allocation and lookup-facing helpers, parses legacy ioctl and rtnetlink route requests into `struct fib_config`, handles route dumps, keeps kernel-generated local/prefix/broadcast routes synchronized with IPv4 address events, validates packet sources against FIB state, and wires per-network-namespace FIB initialization, netdevice notifiers, inet-address notifiers, proc, and rtnetlink handlers.

## Important APIs/Data Structures

- `fib_new_table()` and `fib_get_table()` allocate and find `struct fib_table` instances, with special handling for local/main/default tables and local-table aliasing before custom rules.
- `fib_unmerge()` splits a merged local table from the main table when custom policy rules require independent local routes.
- `fib_flush()` flushes all namespace IPv4 FIB tables and route cache state.
- Address type helpers `inet_addr_type_table()`, `inet_addr_type()`, `inet_dev_addr_type()`, and `inet_addr_type_dev_table()` classify IPv4 addresses through table lookups.
- `fib_compute_spec_dst()` computes the specific destination used for replies/errors from received packets.
- `fib_validate_source()` and `__fib_validate_source()` implement reverse-path/source validation, martian/local-source detection, l3mdev-aware lookup, and optional source mark handling.
- `rtentry_to_fib_config()`, `ip_rt_ioctl()`, `rtm_ipv4_policy`, `fib_gw_from_via()`, and `rtm_to_fib_config()` parse route configuration from old ioctls and rtnetlink.
- `fib_add_ifaddr()`, `fib_modify_prefix_metric()`, and `fib_del_ifaddr()` create/delete local, broadcast, and prefix routes for IPv4 interface addresses.
- `ip_valid_fib_dump_req()` and `inet_dump_fib()` implement route dump validation and iteration.

## Control Flow

Route mutations from rtnetlink flow through `inet_rtm_newroute()` or `inet_rtm_delroute()`: parse netlink into `fib_config`, lock the namespace RTNL context, allocate or find the target table, and call `fib_table_insert()` or `fib_table_delete()`. Legacy `SIOCADDRT`/`SIOCDELRT` goes through `ip_rt_ioctl()`, which translates `struct rtentry` into the same table operations.

Address-driven route changes enter through the inetaddr notifier. `NETDEV_UP` for an address calls `fib_add_ifaddr()`, which adds a host local route, optional explicit broadcast route, prefix route unless `IFA_F_NOPREFIXROUTE`, and network broadcast route. `NETDEV_DOWN` calls `fib_del_ifaddr()`, which carefully avoids deleting shared local/broadcast routes that still belong to another address. Device events call `fib_sync_up()`, `fib_sync_down_dev()`, `fib_sync_mtu()`, `fib_disable_ip()`, and route-cache flushes as link state, MTU, unregister, or VRF upper changes occur.

Per-net initialization first registers notifier ops, allocates the FIB table hash, initializes rules/tables, initializes semantics, creates the `NETLINK_FIB_LOOKUP` socket, and initializes proc support. Global `ip_fib_init()` initializes the trie implementation, registers pernet ops, netdevice and inetaddr notifiers, and IPv4 route rtnetlink handlers.

## Dependencies

The file depends on fib trie/table APIs, `fib_semantics.c` for route-info creation and nexthop helpers, `fib_rules.c` for policy lookup when multiple tables are enabled, IPv4 address state from `devinet.c`, netdevice/l3mdev/VRF helpers, XFRM secpath checks for source validation, rtnetlink/netlink policy helpers, ARP invalidation, route cache flushing, and optional multipath/classid behavior.

## Integration Points

`devinet.c` emits inetaddr notifier events consumed here and calls `fib_modify_prefix_metric()` on address metric replacement. `fib_semantics.c` provides `fib_result_prefsrc()`, `fib_sync_*()`, and route dump helpers used here. `fib_notifier.c` is initialized as part of FIB namespace setup. Userspace integrations include `ip route`, old route ioctls, route dumps, and the specialized `NETLINK_FIB_LOOKUP` interface.

## Risks

Route parsing must reject inconsistent prefixes, unsupported gateway/VIA combinations, invalid nexthop-id mixtures, and bad DSCP/TOS values. Address deletion is high-risk because local and broadcast routes may be shared by primaries, secondaries, promoted addresses, or other prefixes. Source validation has fast paths that deliberately skip full FIB lookup unless custom local routes/rules or rp_filter require it; changes can affect martian filtering and container/VRF behavior. Initialization/teardown ordering matters because the local table may reference main-table data.

## Test/Build Signals

Build signals include IPv4 routing with `CONFIG_IP_MULTIPLE_TABLES`, multipath, classid, l3mdev, and XFRM combinations. Runtime signals include route add/delete via rtnetlink and ioctl, route dumps with filters, address add/delete producing local/prefix/broadcast routes, address metric replacement, link up/down/carrier/MTU/unregister events, VRF upper changes, source validation with rp_filter and IPsec secpath, and net namespace creation/destruction.
