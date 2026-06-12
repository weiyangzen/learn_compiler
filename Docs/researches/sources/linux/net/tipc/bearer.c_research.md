# Research: sources/linux/net/tipc/bearer.c

## Purpose
`bearer.c` implements the generic TIPC bearer layer. A bearer binds TIPC to a media instance such as Ethernet, InfiniBand, or UDP, manages bearer enable/disable, sends and receives packets, tracks device events, exposes netlink operations, and provides loopback tracing support.

## Important APIs/Data Structures
The file uses `media_info_array` to enumerate built-in media. Important helpers include `tipc_media_find()`, `tipc_media_addr_printf()`, `tipc_bearer_find()`, `tipc_bearer_get_name()`, `tipc_bearer_add_dest()`, `tipc_bearer_remove_dest()`, `tipc_enable_bearer()`, `bearer_disable()`, `tipc_enable_l2_media()`, `tipc_disable_l2_media()`, `tipc_l2_send_msg()`, `tipc_bearer_xmit_skb()`, `tipc_bearer_xmit()`, `tipc_bearer_bc_xmit()`, `tipc_bearer_setup()`, `tipc_bearer_cleanup()`, `tipc_bearer_stop()`, loopback attach/detach, and netlink bearer/media dump/get/set functions.

## Control Flow
Bearer enable validates the `media:interface` name, resolves media defaults, enforces priority limits and bearer count, allocates a bearer, asks the media to enable itself, creates discovery and monitoring state, marks the bearer up, publishes it through RCU, and sends any initial discovery skb. Disable clears `up`, deletes node links, disables media, removes discovery, clears the RCU pointer, drops the reference, and deletes monitoring. L2 media attaches a packet handler to a netdevice, initializes node identity from hardware address if needed, sets broadcast address and MTU, and stores the bearer in `dev->tipc_ptr`. Receive filters incoming ETH_P_TIPC packets and passes valid ones to `tipc_rcv()`. Device notifier events reset or disable bearers on link, MTU, address, unregister, and rename changes.

## Dependencies
The implementation depends on TIPC media definitions, discovery, monitor, node, net, netlink, UDP media conditionals, crypto conditionals, packet sockets, netdevice notifier APIs, RCU, RTNL, sk_buff queues, and Ethernet packet headers.

## Integration Points
`core.c` calls `tipc_bearer_setup()` during module init and `tipc_bearer_cleanup()` at exit. Netlink commands call the bearer/media operations. Broadcast code queries bearer MTU and broadcast support and sends via `tipc_bearer_bc_xmit()`. Node/link code updates bearer destination counters and applies bearer properties.

## Risks
Bearer state spans RTNL, RCU, netdevice references, packet handlers, and TIPC node/link state. Disable must synchronize receive paths before freeing device associations. Priority adjustment and max-three-bearer limits affect link selection. Device MTU below TIPC minimum disables or rejects bearers. Crypto transmit paths may consume or replace skbs. The subset source includes duplicated-looking braces near bearer stop, so compilation is an important signal.

## Test/Build Signals
Signals include successful TIPC build across media configurations, netdevice notifier registration, enabling/disabling Ethernet and UDP bearers through netlink, packet receive over ETH_P_TIPC, device down/MTU/address/unregister event handling, bearer property changes, media dump/get/set, and loopback trace packet handling.
