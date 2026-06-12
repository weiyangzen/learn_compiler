# Research: sources/linux/net/l2tp/l2tp_ip.c

## Purpose

`l2tp_ip.c` implements IPv4 plain IP encapsulation for L2TPv3 using IP protocol number 115. It registers a datagram socket protocol for userspace L2TP control frames and an IPv4 protocol handler that demultiplexes incoming L2TP/IP packets between kernel data sessions and userspace control sockets.

## Important APIs and Data Structures

- `struct l2tp_ip_net` holds per-net socket hash and bind tables protected by `l2tp_ip_lock`.
- `struct l2tp_ip_sock` extends `struct inet_sock` with local and peer L2TP connection IDs.
- `__l2tp_ip_bind_lookup()` finds bound control sockets by local/remote IPv4 address, device, and tunnel ID.
- `l2tp_ip_recv()` is the IP protocol handler for `IPPROTO_L2TP`.
- Socket operations include `l2tp_ip_bind()`, `l2tp_ip_connect()`, `l2tp_ip_sendmsg()`, `l2tp_ip_recvmsg()`, `l2tp_ip_getname()`, and `l2tp_ioctl()`.
- `l2tp_ip_protocol`, `l2tp_ip_protosw`, and `l2tp_ip_prot` register protocol receive and socket behavior.

## Control Flow

Module init registers per-net state, the socket protocol, the IPv4 protocol handler for `IPPROTO_L2TP`, and the IPv4 datagram protosw entry. New sockets are hashed and marked with `inet_num = IPPROTO_L2TP` to prevent autobind.

Receive first reads the 32-bit L2TPv3 session ID. A non-zero session ID is a data packet: the handler looks up a global L2TPv3 session, verifies optional cookie/L2-specific data is linear, then calls `l2tp_recv_common()` and consumes the SKB. A zero session ID is a control packet: the handler strips the zero word, validates the control header shape, extracts the tunnel ID, finds a bound userspace socket by destination/source/tunnel ID, applies XFRM policy, resets netfilter state, and queues the packet to that socket.

Userspace control send uses `l2tp_ip_sendmsg()`. It requires either a connected socket or an explicit destination address, allocates an SKB with an IPv4 header gap, prepends a zero session ID to mark the packet as control, copies the user payload, resolves or reuses a route, and sends with `ip_queue_xmit()`. Bind/connect manage local and peer connection IDs in the bind table; autobind is intentionally unsupported.

Socket destruction purges writes and asks the L2TP core to delete any tunnel bound to the socket. Module exit unregisters the protosw, protocol handler, socket protocol, and per-net state.

## Dependencies

The module depends on IPv4 inet datagram infrastructure, IP routing/output, XFRM IPv4 policy checks, socket hash/bind helpers, SKBs, namespace generic storage, and L2TP core helpers for session lookup, receive, socket-to-tunnel lookup, and ioctl behavior.

## Integration Points

`l2tp_core.c` can create kernel L2TP/IP sockets through `sock_create_kern(AF_INET, SOCK_DGRAM, IPPROTO_L2TP)` and bind/connect them using `sockaddr_l2tpip`. The IP receive path delivers data packets to core sessions and control packets to userspace sockets. Netlink tunnel creation selects this encapsulation through `L2TP_ENCAPTYPE_IP`.

## Risks

Control/data demultiplexing depends entirely on the first 32 bits, so malformed packets must be handled before dereferencing deeper headers. Bind lookup must respect namespace, device binding, local/remote addresses, and tunnel ID to avoid delivering control packets to the wrong socket. The socket does not autobind, so callers must bind before connect. Socket destruction can trigger tunnel deletion, which must be race-free with core lookup and receive paths. Sendmsg route handling mixes connected cached routes and per-message destinations.

## Test and Build Signals

Build signals include successful compilation when `CONFIG_L2TP_IP` is enabled. Runtime signals include registering `IPPROTO_L2TP`, creating IPv4 L2TP datagram sockets, bind/connect/getname behavior with connection IDs, delivery of zero-session control packets to userspace, delivery of non-zero-session data packets to L2TP core sessions, XFRM policy enforcement, correct `SIOCOUTQ`/`SIOCINQ` ioctl behavior, and clean per-net exit with empty hash tables.
