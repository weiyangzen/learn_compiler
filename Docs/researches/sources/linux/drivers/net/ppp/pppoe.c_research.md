# Research: sources/linux/drivers/net/ppp/pppoe.c

## Purpose
`pppoe.c` implements PPP over Ethernet as a PPPoX protocol module. It creates PF_PPPOX sockets for `PX_PROTO_OE`, binds connected sockets to Ethernet devices and PPPoE session tuples, receives PPPoE session and discovery frames, exposes PPP channels to the generic PPP layer, and publishes per-network-namespace session state through procfs when enabled.

## Important APIs/Data Structures
- `struct pppoe_net` holds a per-netns RCU hash table of active `pppox_sock` sessions and a spinlock.
- Session lookup is keyed by PPPoE session ID, remote Ethernet address, and local interface index.
- `pppoe_ops` is the socket `proto_ops` table for connect, release, sendmsg, recvmsg, poll, getname, and ioctl.
- `pppoe_chan_ops` provides PPP channel transmit and forward-path callbacks.
- `pppoes_ptype` and `pppoed_ptype` register Ethernet packet handlers for `ETH_P_PPP_SES` and `ETH_P_PPP_DISC`.
- `pppoe_proto` registers the implementation with `register_pppox_proto(PX_PROTO_OE, ...)`.

## Control Flow
Initialization registers per-net state, the socket proto, the PPPoX protocol, packet handlers, and a netdevice notifier. `pppoe_connect()` validates the userspace PPPoE address, tears down an existing session if needed, resolves the named netdevice, inserts the socket in the per-net hash, fills a `ppp_channel`, and registers it with PPP. Session receive enters through the Ethernet packet handler, validates skb shape, trims the PPPoE payload, rejects compressed protocol-field frames, looks up the session, and delivers via `__sk_receive_skb()`. The socket backlog handler either sends packets to `ppp_input()` for bound PPP channels or queues them to the socket receive queue for discovery/session setup users. Transmit paths prepend PPPoE and Ethernet headers before `dev_queue_xmit()`. PADT discovery frames schedule work to unbind the socket outside the receive path.

## Dependencies
The file depends on the netdevice layer, Ethernet packet-type registration, per-net namespace storage, RCU, spinlocks, procfs/seq_file when configured, generic PPP channels, and the PPPoX family dispatcher.

## Integration Points
Userspace connects through PF_PPPOX/PX_PROTO_OE sockets with `sockaddr_pppox`. The generic PPP layer uses `ppp_register_net_channel()` and `pppoe_chan_ops.start_xmit`. Netdevice events such as address, MTU, and down transitions call `pppoe_flush_dev()` to unbind affected sessions. Forwarding/offload code can query `fill_forward_path`.

## Risks
Session lifetime combines socket locks, RCU lookups, spinlocks, netdevice references, and scheduled PADT work; incorrect ordering can cause stale device or socket references. The hash function and compile-time `PPPOE_HASH_BITS` assumptions are important for table layout. Device MTU changes force disconnects because PPP channel MTU is derived from Ethernet MTU. Receive paths intentionally avoid some locks and rely on socket backlog semantics.

## Test/Build Signals
Build signals include `CONFIG_PPPOE`, valid `CONFIG_PPPOE_HASH_BITS`, and successful registration of pernet, proto, PPPoX protocol, packet handlers, and notifier. Runtime signals include `/proc/net/pppoe` entries under procfs, successful PPP channel registration on connect, PADT-induced disconnect, packet delivery over `ETH_P_PPP_SES`, and teardown on netdevice down/MTU/address changes.
