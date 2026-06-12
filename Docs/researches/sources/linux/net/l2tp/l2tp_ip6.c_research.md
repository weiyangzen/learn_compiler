# Research: sources/linux/net/l2tp/l2tp_ip6.c

## Purpose

`l2tp_ip6.c` implements IPv6 plain IP encapsulation for L2TPv3 using IP protocol number 115. It mirrors the IPv4 L2TP/IP module while using IPv6 socket state, address validation, flow labels, control-message routing, and IPv6 protocol registration.

## Important APIs and Data Structures

- `struct l2tp_ip6_net` holds per-net IPv6 L2TP socket hash and bind tables.
- `struct l2tp_ip6_sock` embeds `struct inet_sock`, stores local/peer connection IDs, and embeds `struct ipv6_pinfo`.
- `__l2tp_ip6_bind_lookup()` matches bound sockets by IPv6 local/remote addresses, device, and tunnel ID.
- `l2tp_ip6_recv()` is the IPv6 protocol handler for `IPPROTO_L2TP`.
- Socket operations include `l2tp_ip6_bind()`, `l2tp_ip6_connect()`, `l2tp_ip6_sendmsg()`, `l2tp_ip6_recvmsg()`, `l2tp_ip6_getname()`, and shared `l2tp_ioctl()`.
- `l2tp_ip6_push_pending_frames()` writes the zero session ID for userspace control packets before pushing IPv6 frames.

## Control Flow

Module init registers per-net state, the IPv6 socket protocol, the IPv6 protocol handler, and an IPv6 datagram protosw entry. New sockets are hashed and set to protocol number 115 to prevent autobind.

Receive reads the first 32 bits as the L2TPv3 session ID. Non-zero IDs are treated as kernel data packets: the module looks up an L2TPv3 session, ensures optional cookie and L2-specific fields are linear, and calls `l2tp_recv_common()`. Zero IDs are userspace control packets: the zero word is stripped, the control header is validated, the tunnel ID is extracted, a bound control socket is located by IPv6 addresses/interface/tunnel ID, XFRM IPv6 policy is checked, netfilter state is reset, and the SKB is queued to the socket.

Bind validates IPv6-only addresses, rejects mapped and multicast local addresses, handles link-local scope IDs, checks that a concrete address belongs to the host, records the connection ID, and moves the socket to the bind table. Connect rejects multicast destinations, requires prior bind, runs IPv6 datagram connect, records the peer connection ID, and refreshes bind-table placement.

Sendmsg prepares an IPv6 flow, control options, flow labels, scope/output interface, route lookup, and pending write queue. It reserves a four-byte transport header for the zero session ID and writes it in `l2tp_ip6_push_pending_frames()` before calling `ip6_push_pending_frames()`.

## Dependencies

The module depends on IPv6 datagram sockets, `ipv6_pinfo`, IPv6 address validation and route lookup, flow labels, IPv6 ancillary control handling, XFRM IPv6 policy checks, SKB queues, namespace generic state, and L2TP core helpers. It reuses the IPv4 module's exported `l2tp_ioctl()` helper.

## Integration Points

`l2tp_core.c` can create kernel sockets with `sock_create_kern(AF_INET6, SOCK_DGRAM, IPPROTO_L2TP)` and bind/connect them using `sockaddr_l2tpip6`. Netlink tunnel creation passes IPv6 tunnel addresses and optional UDP zero-checksum attributes for L2TPv3 configurations. Core session lookup and receive handling are shared with IPv4 and UDP encapsulation.

## Risks

IPv6 scope, link-local, mapped address, multicast rejection, flow label, and output-interface handling are more complex than IPv4 and must remain compatible with datagram socket semantics. Control/data demultiplexing has the same first-word sensitivity as IPv4. `l2tp_ip6_push_pending_frames()` mutates the transport header of the first pending SKB, so send path header reservation must stay consistent. Socket destruction flushes pending frames under lock before deleting associated L2TP tunnels; races with receive and tunnel teardown need refcount coverage.

## Test and Build Signals

Build signals include compilation when IPv6 and `CONFIG_L2TP_IP` are enabled. Runtime signals include registering the IPv6 protocol/protosw, IPv6 L2TP socket bind/connect with global and link-local addresses, correct scope ID reporting in `getname`, control packet delivery to userspace sockets, data packet delivery to L2TP core sessions, MSG_ERRQUEUE handling, flow-label/control-message behavior, and clean per-net exit with empty IPv6 L2TP hash tables.
