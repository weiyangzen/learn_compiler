# Research: sources/linux/net/ipv6/addrconf.c

## Purpose
`addrconf.c` implements IPv6 address autoconfiguration and address lifecycle management for Linux network devices. It owns per-interface IPv6 state creation, link-local and router-advertised address generation, duplicate address detection (DAD), temporary/privacy address regeneration, prefix route maintenance, rtnetlink address/link/netconf interfaces, `/proc/net/if_inet6`, and most `/proc/sys/net/ipv6/conf/*` handlers.

This file is the main integration point between IPv6 addressing policy, netdevice notifications, neighbor discovery, route insertion/removal, multicast/anycast membership, and userspace configuration.

## Important APIs/Data Structures
Key exported or externally called APIs:

- `addrconf_init()` / `addrconf_cleanup()` initialize and tear down address configuration, per-net state, rtnetlink handlers, the IPv6 address-label subsystem, the netdevice notifier, and the single-threaded `ipv6_addrconf` workqueue.
- `addrconf_prefix_rcv()` consumes RA Prefix Information Options, updates prefix routes, creates autoconfigured addresses, and emits prefix notifications.
- `addrconf_prefix_rcv_add_addr()` creates or refreshes an address from an RA prefix and manages temporary addresses attached to it.
- `addrconf_add_ifaddr()` / `addrconf_del_ifaddr()` implement legacy ioctl address add/delete paths used through `inet6_ioctl()`.
- `addrconf_set_dstaddr()` handles SIT tunnel destination address configuration.
- `addrconf_add_linklocal()` creates a permanent link-local address and starts DAD.
- `ipv6_dev_get_saddr()` implements RFC source address selection and is exported for IPv6 output paths.
- `ipv6_chk_addr()`, `ipv6_chk_addr_and_flags()`, `ipv6_chk_custom_prefix()`, `ipv6_chk_prefix()`, `ipv6_dev_find()`, and `ipv6_get_ifaddr()` query the address hash/list state.
- `inet6_netconf_notify_devconf()`, `inet6_ifinfo_notify()`, `inet6_fill_ifmcaddr()`, and `inet6_fill_ifacaddr()` provide notification/fill helpers used by rtnetlink and multicast/anycast code.

Core state:

- `struct inet6_dev` is per-netdevice IPv6 state. This file allocates it in `ipv6_add_dev()`, attaches it through `dev->ip6_ptr`, initializes timers, multicast state, sysctls, neighbor parameters, per-device SNMP counters, `addr_list`, `tempaddr_list`, `token`, and copied `struct ipv6_devconf`.
- `struct inet6_ifaddr` is a configured IPv6 address. The file owns allocation, hash insertion, device-list linking, DAD work, lifetimes, flags, prefix route pointer `rt`, optional `peer_addr`, temporary address parent `ifpub`, and state transitions.
- `net->ipv6.inet6_addr_lst` is the per-net namespace hash table for address lookup. It is protected by `addrconf_hash_lock` plus RCU.
- `ipv6_devconf` and `ipv6_devconf_dflt` are compiled default configuration templates copied into each net namespace and device.
- `addrconf_wq` serializes delayed DAD and address lifetime verification work that needs RTNL.
- `addrconf_sysctl[]` maps many `/proc/sys/net/ipv6/conf/*` names to `ipv6_devconf` fields and custom fixup handlers.

Important flags and state transitions:

- Address flags include `IFA_F_TENTATIVE`, `IFA_F_OPTIMISTIC`, `IFA_F_DADFAILED`, `IFA_F_PERMANENT`, `IFA_F_TEMPORARY`, `IFA_F_MANAGETEMPADDR`, `IFA_F_NOPREFIXROUTE`, `IFA_F_NODAD`, `IFA_F_MCAUTOJOIN`, and `IFA_F_STABLE_PRIVACY`.
- Address states include `INET6_IFADDR_STATE_PREDAD`, `INET6_IFADDR_STATE_DAD`, `INET6_IFADDR_STATE_POSTDAD`, `INET6_IFADDR_STATE_ERRDAD`, and `INET6_IFADDR_STATE_DEAD`.
- Device flags such as `IF_READY`, `IF_RS_SENT`, and `IF_RA_RCVD` gate router solicitation and address activation behavior.

## Control Flow
Initialization starts in `addrconf_init()`. It initializes address labels, registers per-net `addrconf_ops`, creates `addrconf_wq`, creates IPv6 state for `blackhole_netdev`, initializes special route entries, registers `ipv6_dev_notf`, schedules address verification, registers AF_INET6 link ops, registers address/netconf rtnetlink handlers, and registers address-label rtnetlink handlers. Cleanup reverses this by unregistering notifiers and per-net state, unregistering rtnetlink AF ops, taking down IPv6 devices in `init_net`, and destroying the workqueue.

Per-net setup in `addrconf_init_net()` allocates the address hash table, clones `ipv6_devconf` and `ipv6_devconf_dflt`, optionally inherits config from another namespace, applies module defaults, clears stable secrets, and registers `all` and `default` sysctl directories. `addrconf_exit_net()` unregisters those sysctls, frees config objects, cancels verification work, checks the address hash is empty, and frees it.

Device lifecycle is driven by `addrconf_notify()`. `NETDEV_REGISTER` allocates an `inet6_dev` when the MTU permits. `NETDEV_UP` restores permanent routes, waits for link readiness, initializes automatic addresses, runs pending DAD, syncs routes, updates MTU state, and notifies link info. `NETDEV_CHANGE` handles readiness transitions, MLD refresh, DAD restart on `IFF_NOARP` changes, and route sync. `NETDEV_CHANGEMTU` updates routes or tears IPv6 down when MTU falls below `IPV6_MIN_MTU`. `NETDEV_DOWN` and `NETDEV_UNREGISTER` call `addrconf_ifdown()`, which removes hash entries, cancels timers/work, optionally preserves permanent non-local addresses on down, removes tempaddr links, emits delete notifications, destroys multicast/anycast state on unregister, unregisters sysctls, and drops the device reference.

Address creation flows through `inet6_rtm_newaddr()` for netlink, `addrconf_add_ifaddr()` for ioctl, `addrconf_prefix_rcv_add_addr()` for RA prefixes, or `addrconf_add_linklocal()` for automatic link-local addresses. All converge on `ipv6_add_addr()`, which validates address type and device state, calls the validator notifier chain when allowed, allocates the `inet6_ifaddr`, allocates the host route with `addrconf_f6i_alloc()`, inserts the address into the namespace hash table, links it into `idev->addr_list` sorted by scope, links temporary addresses into `tempaddr_list`, and calls `inet6addr_notifier_call_chain(NETDEV_UP, ifa)`.

Address deletion flows through `inet6_rtm_deladdr()`, `addrconf_del_ifaddr()`, lifetime expiry in `addrconf_verify_rtnl()`, DAD failure handling, or interface teardown. `ipv6_del_addr()` marks the address dead, removes it from the hash and device lists, updates or deletes prefix routes via `check_cleanup_prefix_route()` and `cleanup_prefix_route()`, cancels DAD work, sends `RTM_DELADDR`, calls the address notifier chain, removes prefsrc route references, and drops the caller reference.

Router Advertisement prefix handling in `addrconf_prefix_rcv()` validates the PIO, updates on-link prefix routes, and if autoconfiguration is enabled for a 64-bit prefix, chooses the IID from an interface token, stable privacy generation, EUI-64 generation, or inherited link-local IID. It then calls `addrconf_prefix_rcv_add_addr()` and `ndisc_ops_prefix_rcv_add_addr()`, and emits `RTM_NEWPREFIX`.

DAD starts with `addrconf_dad_start()`, queues `addrconf_dad_work()`, transitions from `PREDAD` to `DAD`, joins the solicited-node multicast group, sends NS probes, handles optimistic activation, and completes in `addrconf_dad_completed()`. Completion clears tentative/optimistic flags, emits `RTM_NEWADDR`, inserts the host route if needed, joins subnet-router anycast when forwarding, sends MLD/NA/RS as appropriate, bumps route generation, and reschedules lifetime verification for temporary addresses. `addrconf_dad_failure()` handles duplicates, including stable-privacy retry generation and optional device IPv6 disablement when MAC-derived link-local DAD fails with strict `accept_dad`.

Source address selection in `ipv6_dev_get_saddr()` builds destination metadata, then evaluates candidate addresses on the outgoing interface, L3 master, or matching L3 domain. `ipv6_get_saddr_eval()` implements ordered rules for same address, scope, preferred status, home address, outgoing interface, label match, privacy preference, ORCHID match, longest prefix, and optimistic address penalty.

Userspace control is exposed through rtnetlink handlers for `RTM_NEWADDR`, `RTM_DELADDR`, `RTM_GETADDR`, multicast/anycast dumps, `RTM_GETLINK`, and `RTM_GETNETCONF`; through AF-specific link operations for `IFLA_INET6_TOKEN` and `IFLA_INET6_ADDR_GEN_MODE`; through `/proc/net/if_inet6`; and through sysctl handlers that update forwarding, disable IPv6, proxy NDP, address generation mode, stable secret, route-linkdown behavior, XFRM policy bypass, and force-forwarding while emitting netconf notifications.

## Dependencies
Internal kernel subsystems used directly:

- Netdevice lifecycle, RTNL locking, RCU list iteration, per-net namespaces, L3 master/VRF helpers, and netdevice operation locks.
- IPv6 routing via `ip6_route_add()`, `ip6_del_rt()`, `ip6_ins_rt()`, `rt6_*()` helpers, `fib6_info`, `fib6_table`, and l3mdev table selection.
- Neighbor discovery and multicast/anycast via `ndisc_send_ns()`, `ndisc_send_rs()`, `ndisc_send_na()`, `ipv6_mc_*()`, `ipv6_dev_mc_*()`, and `__ipv6_dev_ac_*()`.
- Notifier chains from `addrconf_core.c`: `inet6addr_notifier_call_chain()` and `inet6addr_validator_notifier_call_chain()`.
- Address labels from `addrlabel.c` through `ipv6_addr_label()`.
- Sysctl and rtnetlink frameworks, including strict netlink validation and multicast notification groups.
- Randomness and crypto for RFC4941 temporary IIDs and stable privacy addresses.
- Optional features under build flags: SIT, IPGRE, optimistic DAD, MIPv6, router preference, route info, IPv6 multicast routing, Segment Routing HMAC, procfs, and sysctl.

## Integration Points
`af_inet6.c` calls `addrconf_init()` during IPv6 stack initialization after route, flowlabel, anycast, and neighbor discovery setup, and calls `addrconf_cleanup()` on failure unwind or module cleanup. `af_inet6.c` also routes socket ioctls `SIOCSIFADDR`, `SIOCDIFADDR`, and `SIOCSIFDSTADDR` into this file.

Neighbor discovery supplies Prefix Information Options to `addrconf_prefix_rcv()`, receives DAD/RS/NA calls from DAD completion and router solicitation timers, and uses `addrconf_add_linklocal()` as part of link-local address setup.

Routing depends on this file to add host routes for addresses, prefix routes for on-link/autoconf/manual addresses, multicast routes for interfaces, and route generation bumps after address changes. Address removal must coordinate with route expiry/deletion to avoid stale prefsrc or prefix route state.

Transport and output paths call `ipv6_dev_get_saddr()` to select a source address, and bind paths use `ipv6_chk_addr()` or related helpers to validate local addresses. RPL and MIPv6 optional code use address hash lookups for loop/home-address checks.

Userspace observes and modifies state through rtnetlink (`ip -6 addr`, link protinfo, netconf, multicast/anycast dumps), sysctls (`net.ipv6.conf.*`), and procfs (`/proc/net/if_inet6`).

## Risks
The file has heavy concurrency requirements. Address objects appear in a hash table, per-device lists, temporary-address lists, delayed DAD work, route entries, and netlink dumps. Incorrect reference counting, missing RCU protection, or wrong lock ordering between RTNL, `addrconf_hash_lock`, `idev->lock`, and `ifp->lock` can cause use-after-free, leaks, or deadlocks.

DAD state transitions are delicate. Failures can delete addresses, retry stable privacy addresses, disable IPv6 on a device, emit notifications, and manipulate routes. Races with device down/unregister or link readiness changes are high-risk.

Lifetime arithmetic uses jiffies, HZ conversions, infinity sentinels, and fuzzing. Overflow or off-by-one errors can expire addresses too early, leave routes alive too long, or regenerate temporary addresses repeatedly.

RA prefix handling touches both address and route state. Bugs can accept invalid lifetimes, create too many addresses, ignore policy flags such as `ra_honor_pio_life`/`ra_honor_pio_pflag`, or leave prefix routes inconsistent after address deletion.

Sysctl handlers often need to stage new values and apply them under RTNL. Updating `all`, `default`, and per-device config inconsistently can produce stale behavior or missing netconf notifications.

Stable privacy generation intentionally uses a SHA-1 internal-state shortcut with a fixed block. Changes to data layout, locking, or secret inheritance can silently change generated addresses or weaken collision retry behavior.

## Test/Build Signals
Build coverage should include configurations with `CONFIG_IPV6`, `CONFIG_SYSCTL`, `CONFIG_PROC_FS`, and feature combinations for SIT, IPGRE, optimistic DAD, router preferences, MIPv6, IPv6 multicast routing, Segment Routing, RPL, and IOAM because this file has many conditional paths.

Useful runtime signals include successful IPv6 initialization, creation of `/proc/net/if_inet6`, creation/removal of `/proc/sys/net/ipv6/conf/{all,default,<dev>}`, netlink dumps for `ip -6 addr`, `ip -6 link`, `ip -6 addrlabel`, and `ip netconf show dev <dev>`, plus expected `RTM_NEWADDR`, `RTM_DELADDR`, `RTM_NEWLINK`, `RTM_NEWNETCONF`, and `RTM_NEWPREFIX` events.

Functional tests should exercise manual address add/replace/delete, `IFA_F_NOPREFIXROUTE`, `IFA_F_MANAGETEMPADDR`, multicast autojoin, peer address routes, DAD success/failure, optimistic DAD, temporary address regeneration/deprecation/expiry, RA prefix route add/update/delete, tokenized SLAAC addresses, stable secret and addr-gen-mode changes, device down/up with `keep_addr_on_down`, MTU below `IPV6_MIN_MTU`, VRF/L3 master transitions, and namespace teardown.

