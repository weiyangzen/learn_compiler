# Research: sources/linux/net/ipv4/ip_sockglue.c

## Purpose
`ip_sockglue.c` is the IPv4 socket option and ancillary-data glue layer. It parses and emits IP-level control messages, manages IP socket options, queues and reads error-queue records, controls router-alert sockets, and bridges multicast membership APIs to the IPv4 multicast implementation.

## Important APIs and Data Structures
- Ancillary receive/send APIs: `ip_cmsg_recv_offset()`, `ip_cmsg_recv()`, and `ip_cmsg_send()`.
- Error queue APIs: `ip_icmp_error()`, `ip_local_error()`, and `ip_recv_error()`.
- Socket option APIs: `do_ip_setsockopt()`, `ip_setsockopt()`, `do_ip_getsockopt()`, `ip_getsockopt()`, `ip_sock_set_tos()`, `ip_sock_set_freebind()`, `ip_sock_set_recverr()`, `ip_sock_set_mtu_discover()`, and `ip_sock_set_pktinfo()`.
- Multicast helpers convert `ip_mreq`, `ip_mreqn`, `ip_mreq_source`, `group_req`, `group_source_req`, `group_filter`, and compat forms into `ip_mc_*` calls.
- Core structures include `struct inet_sock`, `struct ipcm_cookie`, `struct msghdr`, `struct cmsghdr`, `struct sock_exterr_skb`, `struct in_pktinfo`, `struct ip_options_rcu`, and `struct ip_ra_chain`.

## Control Flow
Receive-side control message generation starts from `ip_cmsg_recv_offset()`, reads `inet_cmsg_flags()`, and appends requested cmsgs in priority order: packet info, TTL, TOS, received/return options, security context, original destination, checksum, and fragment size.

Transmit-side ancillary parsing in `ip_cmsg_send()` walks `cmsghdr` entries. It accepts socket-level controls through `__sock_cmsg_send()`, IPv4 controls such as `IP_PKTINFO`, `IP_TTL`, `IP_TOS`, `IP_RETOPTS`, and `IP_PROTOCOL`, and optional IPv4-mapped IPv6 packet info.

`do_ip_setsockopt()` first handles simple unlocked bit/value options, then takes RTNL and socket locks where needed for multicast membership, IP options, checksum conversion, unicast/multicast interface selection, and XFRM policy options. `ip_setsockopt()` falls back to netfilter setsockopt for unclaimed option names. `do_ip_getsockopt()` mirrors this by returning simple fields without the socket lock, then locking for multicast filters and protocol reads; `ip_getsockopt()` similarly falls back to netfilter.

Error handling clones ICMP packets or allocates local error skbs, fills `sock_extended_err`, queues them on `sk_error_queue`, and later `ip_recv_error()` copies payload, offender address, timestamps, optional cmsgs, and `IP_RECVERR` metadata to userspace.

## Dependencies
This file depends on IPv4 routing/FIB helpers, IP options, multicast group management, raw router-alert delivery, XFRM user policy, netfilter socket options, LSM peer security contexts, timestamping, compat sockptr copying, RTNL locking, and socket error queues.

## Integration Points
- UDP, raw sockets, and other datagram users call the cmsg and error helpers.
- Multicast option paths integrate with IGMP state through `ip_mc_join_group()`, `ip_mc_leave_group()`, `ip_mc_source()`, `ip_mc_msfilter()`, and query variants.
- Router-alert sockets are linked into `net->ipv4.ra_chain` for `ip_call_ra_chain()` users.
- Netfilter receives unknown IP socket option names after native IPv4 options are excluded.
- XFRM policy options require `CAP_NET_ADMIN` and pass through `xfrm_user_policy()`.

## Risks
- Socket option parsing has many length, compat, and capability cases; incorrect size checks can become ABI or memory-safety bugs.
- Multicast filter sizes can overflow without the explicit `numsrc` bounds enforced here.
- Router-alert removal relies on RCU delayed freeing and socket references.
- Error queue packets overload skb control data for timestamps and packet info; cmsg support depends on correctly prepared metadata.
- `IP_TOS` preserves ECN bits for stream sockets, so callers must not treat it as a blind byte assignment.

## Test/Build Signals
- Build with multicast, compat syscalls, XFRM, netfilter, IPv6, and LSM security enabled.
- Exercise `setsockopt()`/`getsockopt()` for simple flags, IP options, multicast joins/leaves/source filters, `IP_UNICAST_IF`, `IP_MULTICAST_IF`, `IP_LOCAL_PORT_RANGE`, `IP_RECVERR`, and netfilter fallback options.
- Runtime checks should cover ancillary data from `recvmsg()`, ICMP/local error queue reads with `MSG_ERRQUEUE`, router-alert registration/removal, and compat `MCAST_MSFILTER` ABI behavior.
