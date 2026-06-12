# Research: sources/linux/net/l2tp/l2tp_eth.c

## Purpose

`l2tp_eth.c` implements the L2TPv3 ethernet pseudowire driver. It creates one virtual ethernet netdevice per L2TP ethernet session, transmits netdevice frames through the L2TP core, receives L2TP payloads back into the networking stack, and registers pseudowire create/delete operations with the L2TP generic netlink layer.

## Important APIs and Data Structures

- `struct l2tp_eth` is the netdevice private data and stores the backing `struct l2tp_session`.
- `struct l2tp_eth_sess` is session-private data and stores the RCU-protected netdevice pointer.
- `l2tp_eth_dev_setup()`, `l2tp_eth_dev_init()`, and `l2tp_eth_dev_uninit()` configure ethernet device behavior, random MAC address, broadcast address, lock classes, stats, and RCU teardown.
- `l2tp_eth_dev_xmit()` transmits outbound ethernet frames with `l2tp_xmit_skb()`.
- `l2tp_eth_dev_recv()` accepts decapsulated L2TP payloads and forwards them to the virtual netdevice with `dev_forward_skb()`.
- `l2tp_eth_create()` creates the L2TP session and netdevice, registers both under RTNL, and publishes the device pointer.
- `l2tp_eth_nl_cmd_ops` registers `session_create` and `session_delete` callbacks for `L2TP_PWTYPE_ETH`.

## Control Flow

Module init registers ethernet pseudowire operations with `l2tp_nl_register_ops()`. A netlink session-create command for `L2TP_PWTYPE_ETH` reaches `l2tp_eth_create()`, which chooses either a user-provided interface name or `l2tpeth%d`, creates an L2TP session with private ethernet storage, allocates a netdevice, adjusts MTU/headroom based on tunnel encapsulation, initializes session callbacks, and registers the session and netdevice while holding RTNL. On success it stores the netdevice name in `session->ifname`, publishes the RCU device pointer, and pins the module.

Transmit starts in the virtual device `ndo_start_xmit` method. It calls the core `l2tp_xmit_skb()` and updates per-device drop or transmit counters. Receive starts when `l2tp_recv_common()` calls `session->recv_skb`; the ethernet driver validates an ethernet header, resets security path, checksum, hash, dst, and netfilter state, then forwards the SKB into the virtual device receive path.

Deletion flows through the pseudowire delete callback or session close. `l2tp_eth_delete()` takes RTNL, unregisters the netdevice if still present, and drops the module reference. Device uninit clears the RCU pointer in session-private storage.

## Dependencies

The driver depends on L2TP core exported APIs, generic netlink pseudowire registration, Linux netdevice/ethernet helpers, RTNL locking, RCU pointer access, per-CPU dynamic stats, socket MTU helpers, IPv4/IPv6/UDP header sizes, and XFRM-aware tunnel MTU calculation through the core.

## Integration Points

`l2tp_netlink.c` invokes this module through `l2tp_nl_cmd_ops` for `L2TP_PWTYPE_ETH`. `l2tp_core.c` provides session allocation, registration, deletion, receive callback invocation, and transmit encapsulation. `l2tp_debugfs.c` calls `session->show`, which prints the interface name. The netdevice integrates with normal Linux tools and bridge/IP configuration as an ethernet interface.

## Risks

Session and netdevice lifetimes are intertwined. The extra session ref during device registration, RTNL protection, RCU-published device pointer, and module reference must remain balanced to avoid use-after-free or module unload during active devices. MTU adjustment depends on route/socket state; if underlay overhead is unavailable, the device keeps default MTU behavior. Receive must reset outer tunnel metadata before reinjecting frames, or upper layers may see stale dst, netfilter, hash, checksum, or secpath state.

## Test and Build Signals

Build signals include compilation when `CONFIG_L2TP_ETH` and `CONFIG_L2TP_V3` are enabled. Runtime signals include netlink creation of ethernet pseudowire sessions, creation of named or enumerated `l2tpeth*` devices, successful TX/RX counter updates, correct MTU/headroom for UDP and IP tunnels, bridge compatibility, debugfs interface output, and clean device/session teardown under module unload or tunnel deletion.
