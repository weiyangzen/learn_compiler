# Research: sources/linux/net/hsr/hsr_netlink.c

## Purpose

`hsr_netlink.c` implements the rtnetlink and generic netlink control plane for HSR and PRP devices. It creates and destroys `hsr` netdevices, exports link attributes, sends asynchronous ring/node events, and serves userspace queries for node status and node lists.

## Important APIs and Data Structures

- Rtnetlink integration is through `hsr_link_ops`, `hsr_policy`, `hsr_newlink()`, `hsr_dellink()`, and `hsr_fill_info()`.
- Generic netlink integration is through `hsr_genl_family`, `hsr_genl_policy`, `hsr_mcgrps`, and `hsr_ops`.
- Event APIs exported to other HSR code are `hsr_nl_ringerror()` and `hsr_nl_nodedown()`.
- Query handlers are `hsr_get_node_status()` and `hsr_get_node_list()`.
- Module lifecycle entry points are `hsr_netlink_init()` and `hsr_netlink_exit()`.

## Control Flow

Rtnetlink `newlink` validates namespace consistency, slave presence, distinct slave/interlink devices, requested protocol, and HSR version before calling `hsr_dev_finalize()`. `dellink` synchronously deletes timers, tears down debugfs, ports, self-node state, and node databases, then queues netdevice unregistration. `fill_info` reports slave/interlink ifindexes, supervision address, sequence number, HSR version, and HSR/PRP protocol.

Generic netlink event functions allocate atomic skbs, add node/interface attributes, and multicast to the HSR group. Node-status queries validate the HSR master, collect frame-registry state through `hsr_get_node_data()`, and reply with per-slave ages, sequence numbers, and optional MAC-B mapping. Node-list queries stream known node addresses, restarting a multipart reply if the skb fills.

## Dependencies

The file depends on rtnetlink, generic netlink, net namespaces, `hsr_main.h`, `hsr_device.h`, and `hsr_framereg.h`. It also uses UAPI HSR link attributes and HSR generic netlink command/attribute IDs through `hsr_netlink.h`.

## Integration Points

Creation delegates actual device setup to `hsr_dev_finalize()`. Deletion coordinates with timer, debugfs, port, self-node, and node database teardown. Event notifications are called from failure/prune paths elsewhere in HSR, while query handlers expose the frame registry's node data to userspace tools.

## Risks

Netlink message construction uses atomic allocation in event paths, so allocation or attribute failure only logs warnings. `hsr_get_node_status()` keeps RCU protection while building the reply and must release it on every failure path. Node-list restart logic must preserve iterator state without duplicating or skipping entries when `-EMSGSIZE` occurs. Protocol validation rejects PRP with explicit version attributes and interlink use, so user-visible compatibility depends on these checks.

## Test and Build Signals

Build signals include valid rtnl link registration, generic netlink family registration, and `MODULE_ALIAS_RTNL_LINK("hsr")`. Behavioral signals include `ip link add type hsr` validation errors for missing or duplicate slaves, correct `ip -d link` attribute dumps, successful generic netlink node-status/list replies, and multicast ring/node-down events without skb leaks on attribute failure.
