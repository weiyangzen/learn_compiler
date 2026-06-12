# Research: sources/linux/net/ipv6/af_inet6.c

## Purpose
`af_inet6.c` implements the PF_INET6 socket family entry point and orchestrates IPv6 stack initialization. It provides IPv6 socket creation, bind, release, getname, ioctl, send/receive dispatch, protocol switch registration, IPv6 packet type registration, per-net MIB/proc setup, and the ordered init/unwind sequence for the IPv6 subsystem.

## Important APIs/Data Structures
Socket family and protocol switch state:

- `static struct list_head inetsw6[SOCK_MAX]` is the per-socket-type protocol switch table consulted by `inet6_create()`.
- `static DEFINE_SPINLOCK(inetsw6_lock)` protects registration and unregistration.
- `inet6_family_ops` registers PF_INET6 with `.create = inet6_create`.
- `inet6_stream_ops` and `inet6_dgram_ops` provide `struct proto_ops` for stream and datagram IPv6 sockets.

Configuration:

- `struct ipv6_params ipv6_defaults` stores module defaults for `disable_ipv6` and `autoconf`.
- Module parameters include `disable`, `disable_ipv6`, and `autoconf`.

Exported or externally used APIs:

- `inet6_sock_destruct()` chains IPv6-specific cleanup and generic inet socket destruction.
- `inet6_bind()`, `inet6_bind_sk()`, and `__inet6_bind()` implement IPv6 bind semantics.
- `inet6_release()` closes IPv6 multicast/anycast socket state and calls generic release.
- `inet6_cleanup_sock()` frees packet options, PMTU skb state, flowlabel lists, and transmit options.
- `inet6_getname()` implements getpeername/getsockname for IPv6 sockets.
- `inet6_ioctl()` handles IPv6 route and address ioctls and delegates protocol-specific ioctls.
- `inet6_compat_ioctl()` handles compat routing ioctls when `CONFIG_COMPAT` is enabled.
- `inet6_sendmsg()` and `inet6_recvmsg()` dispatch to protocol send/receive methods with optimized indirect calls for TCP/UDP.
- `inet6_register_protosw()` and `inet6_unregister_protosw()` let transports register socket type/protocol mappings.
- `inet6_sk_rebuild_header()` rebuilds route/destination cache state for connected sockets.
- `ipv6_opt_accepted()` checks whether received IPv6 options should be delivered to a socket.

Init and per-net structures:

- `ipv6_packet_type` registers ETH_P_IPV6 receive handlers `ipv6_rcv` and `ipv6_list_rcv`.
- `inet6_net_ops` initializes per-net IPv6 sysctl defaults, ICMPv6 settings, flowlabel settings, IOAM IDs, MIBs, and proc entries.

## Control Flow
Socket creation begins in `inet6_create()`. It validates protocol range, looks up a matching `struct inet_protosw` in `inetsw6[sock->type]`, attempts module autoloading with specific and generic aliases when no protocol is found, checks raw-socket capability, allocates a `struct sock`, initializes IPv6 and IPv4-compatible inet fields, sets default hop limits, multicast behavior, PMTU policy, bindv6only, txrehash, and transport callbacks, optionally hashes raw sockets, calls the transport `.init`, and runs the cgroup inet socket BPF hook.

Binding flows through `inet6_bind_sk()`. Protocol-specific `.bind` can override the generic path. Otherwise cgroup bind BPF runs first, then `__inet6_bind()` validates family, multicast/stream restrictions, privileged ports, socket state, v4-mapped behavior, link-local scope IDs, local address existence or nonlocal-bind permissions, and port allocation. Non-any, non-mapped IPv6 binds force `sk_ipv6only` while reserving the port and are rolled back if `get_port` or post-bind BPF fails.

Release and cleanup are split. `inet6_release()` closes per-socket IPv6 multicast and anycast memberships before `inet_release()`. `inet6_cleanup_sock()` frees IPv6 packet options, PMTU queued skb state, flowlabels, and tx options; `inet6_sock_destruct()` combines it with `inet_sock_destruct()`.

Name lookup in `inet6_getname()` fills `sockaddr_in6` from connected peer or local receive/source address, exposes flow label when requested, runs cgroup sockaddr hooks, and computes `sin6_scope_id`.

Ioctl dispatch handles IPv6 route add/delete through `ipv6_route_ioctl()`, address add/delete through `addrconf_add_ifaddr()` and `addrconf_del_ifaddr()`, SIT destination setup through `addrconf_set_dstaddr()`, and otherwise delegates to the current protocol's ioctl method.

Protocol switch registration in `inet6_register_protosw()` rejects invalid socket types and attempts to override permanent protocols, then inserts new entries after permanent entries so wildcard matching does not supersede permanent protocols. Unregistration refuses permanent entries and uses RCU deletion plus `synchronize_net()`.

Stack initialization in `inet6_init()` initializes switch lists and raw hash state, optionally exits early when the IPv6 module is administratively disabled, then registers TCP/UDP/raw/ping protocols, initializes rawv6, registers PF_INET6, registers per-net state, and brings up IPv6 subsystems in order: multicast routing, ICMPv6, neighbor discovery, IGMPv6, proc files, routes, late NDISC, flowlabels, anycast, address configuration, extension headers, fragmentation, UDPv6, UDP offload, TCPv6, packet receive handler, pingv6, CALIPSO, Segment Routing, RPL, IOAM, late IGMPv6, and sysctl. Every failure label unwinds already initialized subsystems in reverse order.

## Dependencies
This file depends on the generic socket layer, inet common code, TCP, UDP, rawv6, ping, BPF cgroup hooks, capabilities, IPv4 compatibility helpers, IPv6 route lookup, address configuration, neighbor discovery, multicast, flowlabels, extension headers, fragmentation, CALIPSO, Segment Routing, RPL, IOAM, XFRM, procfs, sysctl, and packet receive registration.

Important dependencies on the other listed files:

- Calls `addrconf_init()` / `addrconf_cleanup()` during stack init/unwind.
- Dispatches address ioctls to `addrconf_add_ifaddr()`, `addrconf_del_ifaddr()`, and `addrconf_set_dstaddr()`.
- Uses address classification and constants provided through the addrconf core/IPv6 headers.

## Integration Points
The kernel socket layer reaches this file after `sock_register(&inet6_family_ops)`, making `socket(AF_INET6, ...)` enter `inet6_create()`.

Transport modules register their `struct inet_protosw` entries through `inet6_register_protosw()`; creation then binds socket operations and protocol implementation from those entries.

Packet input begins at `ipv6_packet_type`, which attaches ETH_P_IPV6 frames to `ipv6_rcv()` and `ipv6_list_rcv()`.

Network namespaces are initialized through `register_pernet_subsys(&inet6_net_ops)`, which allocates IPv6 MIBs and proc entries that other IPv6 files update and expose.

Address configuration and routing are reached through socket ioctls, bind validation, route rebuild, and stack initialization order.

## Risks
Initialization ordering is critical. Several subsystems create sockets, depend on route tables, or emit address/netlink state. Moving `addrconf_init()`, route init, raw socket init, or `sock_register()` can create boot-time failures or unwind leaks.

Failure unwinding is long and label-based. A missing cleanup call or an out-of-order cleanup can leave registered protocols, packet handlers, proc entries, per-net state, or rtnetlink handlers behind.

`inet6_create()` uses RCU protocol-table lookup plus module autoload retries. Incorrect matching or registration ordering can choose the wrong transport for wildcard protocol requests or allow non-permanent protocols to shadow permanent ones.

Bind handling must keep IPv4-mapped and native IPv6 semantics consistent. Mistakes around `sk_ipv6only`, scope IDs, nonlocal bind permissions, L3 device binding, or rollback after `get_port()` can create security or compatibility regressions.

`IPV6_ADDRFORM` can change `sk->sk_prot`; this file uses `READ_ONCE()` before protocol dispatch. New paths must preserve that pattern.

Cleanup of IPv6 tx/rx options and flowlabels is memory-accounted. Missing `txopt_put()`, skb frees, or `sk_omem_alloc` adjustment would leak socket memory accounting.

## Test/Build Signals
Build coverage should include IPv6 built-in and module configurations, `CONFIG_COMPAT`, procfs, sysctl, TCP/UDP/raw/ping IPv6 transports, and optional CALIPSO, Segment Routing, RPL, IOAM, tunnel, and XFRM support.

Runtime signals include successful `socket(AF_INET6, SOCK_STREAM/SOCK_DGRAM/SOCK_RAW, ...)`, protocol autoload attempts for non-built-in transports, successful bind to `::`, loopback, link-local with scope ID, v4-mapped addresses when not IPv6-only, and expected failures for invalid scopes, unavailable local addresses, and raw sockets without `CAP_NET_RAW`.

Initialization tests should verify `/proc/net/tcp6`, `/proc/net/udp6`, raw6 and misc proc entries when configured, MIB allocation per namespace, ETH_P_IPV6 packet reception registration, address configuration availability, and correct cleanup on injected init failures or namespace teardown.

