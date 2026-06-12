# Research: sources/linux/net/ieee802154/socket.c

## Purpose
This file implements the AF_IEEE802154 socket family for Linux IEEE 802.15.4 traffic. It provides two user-visible socket styles: raw sockets that transmit and receive complete IEEE 802.15.4 frames, and datagram sockets that build/consume MAC data frames around user payloads. It also registers an `ETH_P_IEEE802154` packet handler so incoming frames can be cloned to raw sockets and delivered to matching datagram sockets.

## Important APIs and Data Structures
- `ieee802154_create()` is the socket-family create hook and selects raw versus datagram protocol/ops based on `sock->type`.
- `ieee802154_raw_prot` and `ieee802154_raw_ops` wire generic socket operations to raw-specific bind/send/receive/hash paths.
- `ieee802154_dgram_prot` and `ieee802154_dgram_ops` provide MAC datagram behavior, including address binding, connect/disconnect, send, receive, ioctl, and IEEE 802.15.4 socket options.
- `struct dgram_sock` extends `struct sock` with `src_addr`, `dst_addr`, bound/connected flags, ACK/LQI preferences, and security override fields.
- `raw_head/raw_lock` and `dgram_head/dgram_lock` are global hlist registries for delivering received frames to open sockets.
- `ieee802154_packet_type` registers the ingress hook for `ETH_P_IEEE802154`.

## Control Flow
Socket creation rejects non-init network namespaces, checks raw-socket `CAP_NET_RAW`, allocates a `struct sock`, assigns the right proto ops, initializes/destructs receive queues, and hashes the socket into the relevant global list. Raw bind resolves an IEEE 802.15.4 address to a net device and stores the bound ifindex. Raw send selects the bound device or the first IEEE 802.15.4 device, copies the user-provided frame into an skb, sets `ETH_P_IEEE802154`, and queues it with `dev_queue_xmit()`.

Datagram bind resolves and records a source IEEE 802.15.4 address. Datagram connect records a destination only after bind; send chooses a destination from `msg_name` or the connected peer, selects a device from the bound source or first WPAN device, initializes MAC control block fields, calls `wpan_dev_hard_header()`, appends payload, and transmits. Datagram receive copies the queued skb to userspace, fills source sockaddr data from `mac_cb(skb)->source`, and optionally returns LQI as a control message.

Incoming frames enter `ieee802154_rcv()`. The raw path clones every matching frame for raw sockets. If the device is `ARPHRD_IEEE802154` and the packet is not `PACKET_OTHERHOST`, the datagram path finds matching sockets by bound long or short address, clones to all but the last match, and transfers ownership of the original skb to the last receiver.

## Dependencies
This file depends on core socket and skb APIs, netdevice lookup/reference APIs, `struct ieee802154_addr`, `struct sockaddr_ieee802154`, WPAN netdev helpers such as `wpan_dev_hard_header()`, and MAC control block helpers such as `mac_cb_init()` and `mac_cb()`. Device matching relies on `ARPHRD_IEEE802154`, `dev_getbyhwaddr_rcu()`, `dev_get_by_index()`, `dev_getfirstbyhwtype()`, and per-device `ieee802154_ptr` fields.

## Integration Points
The file registers `PF_IEEE802154` with `sock_register()` and registers packet ingress with `dev_add_pack()`. It exposes module metadata and `MODULE_ALIAS_NETPROTO(PF_IEEE802154)` for automatic loading. It also forwards SIOCGIFADDR/SIOCSIFADDR ioctls to IEEE 802.15.4 netdev `ndo_do_ioctl()` handlers.

## Risks
The implementation is explicitly limited to `init_net`, so container/network-namespace use returns `-EAFNOSUPPORT`. Global socket lists require correct lock usage to avoid delivery races. Address-to-device lookup depends on valid `ieee802154_ptr` device state and careful device reference management. Raw sockets can inject complete frames and are therefore gated by `CAP_NET_RAW`. Datagram receive currently copies from offset zero and has a FIXME about skipping headers, so payload semantics depend on what lower layers place in the skb.

## Test and Build Signals
Build coverage comes from compiling the IEEE 802.15.4 socket module and ensuring `proto_register()`, `sock_register()`, and `dev_add_pack()` succeed at module init. Runtime signals include creating `SOCK_RAW` and `SOCK_DGRAM` AF_IEEE802154 sockets, bind/connect/send/recv paths, `SIOCINQ/SIOCOUTQ`, `WPAN_WANTACK`, `WPAN_WANTLQI`, and security socket options. The inspected snapshot contains duplicated `return -EOPNOTSUPP;` and duplicated `.getname` initializer lines in the datagram section, which are worth treating as build/style warning signals if this subset is compiled as-is.
