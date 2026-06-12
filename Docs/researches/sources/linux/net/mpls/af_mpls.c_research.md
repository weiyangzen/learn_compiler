# Research: sources/linux/net/mpls/af_mpls.c

## Purpose

`af_mpls.c` is the core Linux MPLS forwarding and control-plane implementation. It receives MPLS unicast Ethernet packets, resolves label forwarding entries, rewrites or pops label stacks, manages per-netns MPLS route tables and sysctls, exports route/device configuration over rtnetlink, tracks MPLS per-device statistics, and reacts to netdevice lifecycle events.

## Important APIs/Data Structures

- `mpls_forward()` is the packet receive path registered for `ETH_P_MPLS_UC`.
- `struct mpls_route_config` is the transient rtnetlink parse/build representation for route updates.
- `struct mpls_route` and `struct mpls_nh` come from `internal.h` and store label routes plus packed nexthops.
- `mpls_route_input_rcu()`, `mpls_route_update()`, `resize_platform_label_table()`, and `mpls_platform_labels()` manage the per-netns platform label table.
- `nla_put_labels()` and `nla_get_labels()` serialize and validate MPLS label arrays for netlink and are exported for other MPLS modules.
- `mpls_output_possible()`, `mpls_dev_mtu()`, `mpls_pkt_too_big()`, and `mpls_stats_inc_outucastpkts()` are exported helpers used by MPLS tunnel code.
- `mpls_rtnl_msg_handlers`, `mpls_af_ops`, `mpls_dev_notifier`, and `mpls_net_ops` bind MPLS into rtnetlink, rtnl address-family stats, netdevice notifications, and net namespace setup.

## Control Flow

On ingress, `mpls_forward()` validates the receiving `mpls_dev`, increments RX stats, requires per-device input to be enabled, pulls the first shim header, decodes the label, looks up the label in the RCU-protected platform table, and selects a nexthop. Multipath selection hashes up to four labels and, at bottom of stack, IPv4/IPv6 header fields; dead or link-down nexthops are skipped when possible.

Forwarding pops the incoming label, decrements TTL, checks the output device and MTU, reserves link-layer plus MPLS headroom, and either pushes replacement labels or performs penultimate-hop popping via `mpls_egress()`. Egress updates IPv4 TTL/checksum or IPv6 hop limit according to route/global TTL propagation policy, records output stats, then transmits through the appropriate neighbour table.

Route creation enters through `mpls_rtm_newroute()`, parses rtnetlink attributes in `rtm_to_route_config()`, validates input labels, builds single or multipath nexthops, assigns devices through direct OIF or IPv4/IPv6 FIB lookup, allocates a packed `struct mpls_route`, and installs it with `mpls_route_update()` under `platform_mutex`. Deletion, dump, and getroute paths share the same label table and netlink encoders.

Device events call `mpls_dev_notify()`, which creates or destroys per-device MPLS state, toggles nexthop dead/linkdown flags, adjusts alive nexthop counts, and emits route notifications. Per-net initialization registers `net/mpls` sysctls and default TTL propagation settings; resizing platform labels can add reserved IPv4/IPv6 explicit-null loopback routes.

## Dependencies

This file depends on `internal.h`, MPLS UAPI label constants, `net/mpls.h`, skb/GSO helpers, rtnetlink and netconf APIs, neighbour transmit APIs, IPv4 and optional IPv6 route lookup, per-net sysctls, RCU/seqcount synchronization, netdevice notifiers, and optional IP tunnel encapsulation ops for MPLS-over-GRE headroom.

## Integration Points

It registers the MPLS packet handler with `dev_add_pack()`, rtnetlink handlers for `RTM_NEWROUTE`, `RTM_DELROUTE`, `RTM_GETROUTE`, and `RTM_GETNETCONF`, AF_MPLS stats callbacks, and per-netns sysctls. `mpls_iptunnel.c` uses its exported output/MTU/label/stats helpers. User space interacts through `ip -f mpls route`, netconf dumps, and `net/mpls/*` sysctls. Netdevice drivers integrate through `dev->mpls_ptr`, `mpls_features`, carrier flags, neighbour output, and per-device stats.

## Risks

Packet-path correctness depends on RCU and seqcount reads of a resizable label table. Route memory is capped by `MAX_MPLS_ROUTE_MEM`, so large multipath or label stacks can fail with `-EINVAL`. TTL propagation must avoid underflow and preserve IPv4 checksums. Multipath hash parsing must avoid pulling beyond skb data. Netdevice down/unregister races are handled through notifier-updated nexthop flags and netdev references; mistakes can produce stale devices or incorrect route notifications. Label parsing rejects reserved or malformed labels, but user-visible error behavior depends on strict netlink validation mode.

## Test/Build Signals

Build signals include `CONFIG_MPLS_ROUTING`, optional `CONFIG_INET`, `CONFIG_IPV6`, and `CONFIG_NET_IP_TUNNEL`. Runtime signals include successful module init/exit, `ip -f mpls route add/del/show/get`, `net.mpls.platform_labels` resizing, MPLS forwarding over live and down devices, explicit-null pop behavior, route notifications on device up/down/unregister, per-device MPLS stats, and GSO-sized packet MTU checks.
