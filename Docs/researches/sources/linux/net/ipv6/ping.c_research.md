# Research: sources/linux/net/ipv6/ping.c

## Purpose
This file implements IPv6 support for datagram ping sockets using ICMPv6. It wires the generic ping socket layer into IPv6 routing, control messages, ICMPv6 checksums, proc reporting, and protocol registration.

## Important APIs/Data Structures
`pingv6_prot` is the IPv6 ping `struct proto`, and `pingv6_protosw` registers SOCK_DGRAM/IPPROTO_ICMPV6 using `inet6_sockraw_ops`. `ping_v6_sendmsg()` is the main send path. `pingv6_ops` is populated with IPv6-specific error, control-message, ICMP conversion, and address-check helpers at init time.

## Control Flow
`ping_v6_pre_connect()` validates sockaddr length before running the cgroup BPF IPv6 connect hook. `ping_v6_sendmsg()` validates the user ICMPv6 header through `ping_common_sendmsg()`, resolves destination and output interface from msg name, connected state, sticky pktinfo, multicast/unicast defaults, and control messages, rejects invalid scope or mapped addresses, builds a `flowi6`, performs route lookup, prepares a fake ping header, appends data with `ip6_append_data()`, and sends with `icmpv6_push_pending_frames()`. Proc support creates `/proc/net/icmp6` per namespace when procfs is enabled.

## Dependencies
It depends on generic ping socket helpers, IPv6 datagram routing/control APIs, ICMPv6 output, BPF cgroup connect hooks, procfs seq iteration, and raw IPv6 socket ops.

## Integration Points
`pingv6_init()` registers the protocol switch and updates generic ping IPv6 operation pointers. `pingv6_exit()` restores dummy operations and unregisters proc/protosw state. The socket is user-visible as AF_INET6/SOCK_DGRAM/IPPROTO_ICMPV6 ping.

## Risks
Scope-id and bound-device validation are important for link-local and device-bound sockets. Control-message tx options are parsed but then dropped for unimplemented option changes. Error cleanup must flush pending frames after failed append. The dummy operation pointers matter when IPv6 is modular or exiting.

## Test/Build Signals
Signals include creating IPv6 datagram ping sockets, sending echo requests with connected and unconnected sockets, link-local scope-id validation, BPF connect hook execution, `/proc/net/icmp6` entries, and correct cleanup through `pingv6_exit()`.
