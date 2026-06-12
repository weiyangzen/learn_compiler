# Research: sources/linux/net/ipv4/ipmr.c

## Purpose
Implements IPv4 multicast routing: multicast forwarding cache (MFC) management, virtual interfaces (VIFs), multicast-router socket options, rtnetlink route/link operations, procfs dumps, PIM register handling, and per-net namespace lifecycle. It is the IPv4-specific layer over the common multicast routing helpers in `ipmr_base.c`.

## Important APIs/Data Structures
Key structures are `struct mr_table`, `struct mfc_cache`, `struct vif_device`, `struct mfcctl`, `struct vifctl`, and local `struct ipmr_rule`/`struct ipmr_result` for multicast routing rules. Exported or externally used APIs include `ip_mroute_setsockopt`, `ip_mroute_getsockopt`, `ipmr_sk_ioctl`, `ipmr_ioctl`, `ipmr_compat_ioctl`, `ip_mr_input`, `ip_mr_output`, `pim_rcv_v1`, `ipmr_get_route`, and `ip_mr_init`. Internal registries include the `mrt_cachep` slab cache, `mrt_lock`, `mfc_unres_lock`, `ip_mr_notifier`, `pim_protocol`, `ipmr_net_ops`, and rtnetlink handlers for `RTNL_FAMILY_IPMR`.

## Control Flow
Initialization creates the MFC slab, registers per-net state, netdevice notifier, optional PIM protocol, and rtnetlink handlers. Per net namespace setup initializes notifier/rule state and optional `/proc/net/ip_mr_vif` and `/proc/net/ip_mr_cache`. Userspace configures VIFs and MFCs through multicast socket options or rtnetlink `RTM_NEWROUTE`/`RTM_DELROUTE`. Packet input uses `ipmr_fib_lookup` to select a table, finds exact or wildcard cache entries, forwards resolved packets through `ip_mr_forward`, and queues unresolved packets through `ipmr_cache_unresolved` with upcalls to the routing daemon. Expiration removes timed-out unresolved entries and reports failures.

## Dependencies
Depends on IPv4 routing, fib rules, rtnetlink, net namespaces, netdevice notifiers, rhashtable-backed common MFC helpers, IGMP/PIM support, procfs, IP tunnel devices for DVMRP tunnels, and optional `CONFIG_IP_MROUTE_MULTIPLE_TABLES`, `CONFIG_IP_PIMSM_V1`, `CONFIG_IP_PIMSM_V2`, and compat ioctl support.

## Integration Points
Integrates with raw IPv4 packet receive/output paths via `ip_mr_input` and `ip_mr_output`, multicast daemon control sockets, netlink route dumps and events, fib notifier chains, `inet_add_protocol` for PIM, netdevice events for VIF cleanup, procfs sequence iterators, and common multicast helpers in `ipmr_base.c`.

## Risks
The code is concurrency-heavy: resolved entries are RCU/list protected, unresolved entries use a separate spinlock, and VIF device pointers use RCU plus RTNL. Cache resolution and packet queuing can leak or drop traffic if timer, queue length, or daemon upcall handling is wrong. VIF deletion must coordinate multicast forwarding device config, notifier events, and unregister queues. Netlink validation and compat ioctl paths accept privileged userspace data, so offset, table, TTL, and parent VIF validation are security-sensitive.

## Test/Build Signals
Build coverage depends on multicast routing config and optional PIM/procfs/multiple-table flags. Useful runtime signals are successful `ip mroute` add/delete/dump, `/proc/net/ip_mr_vif`, `/proc/net/ip_mr_cache`, PIM register receive, netlink `RTM_NEWCACHEREPORT`, unresolved-cache timeout behavior, and namespace teardown without leaked VIF devices.
