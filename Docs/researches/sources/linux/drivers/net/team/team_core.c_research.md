# Research: sources/linux/drivers/net/team/team_core.c

## Purpose
`team_core.c` implements the Linux Ethernet team virtual network device. It owns team device creation, mode registration and switching, port add/remove, receive and transmit dispatch, option registration, queue override, carrier and port-change notifications, generic netlink request handling, rtnetlink operations, netdevice operations, ethtool support, and module lifecycle.

## Important APIs/data structures
Externally used APIs include `team_mode_register()`, `team_mode_unregister()`, `team_options_register()`, `team_options_unregister()`, `team_option_inst_set_change()`, `team_options_change_check()`, `team_modeop_port_enter()`, and `team_modeop_port_change_dev_addr()`.

Important internal structures include `struct team`, `struct team_port`, `struct team_option_inst`, `struct team_mode_item`, option tables `team_options[]`, operation tables `team_netdev_ops`, `team_ethtool_ops`, `team_header_ops`, `team_link_ops`, `team_nl_family`, and notifier `team_notifier_block`. Mode behavior is abstracted through `struct team_mode` and `struct team_mode_ops`.

## Control flow
Module initialization registers the rtnetlink link type, generic netlink family, and netdevice notifier. Creating a team device through rtnetlink calls `team_setup()`, `team_init()`, `team_newlink()`, and default option registration. Userspace changes the `mode` option through generic netlink; `team_change_mode()` looks up a registered mode, calls old mode exit, resets operations, initializes the new mode, and adjusts receive/transmit callbacks.

Port addition validates device type and loop constraints, allocates `team_port`, links upper/lower devices, copies or restores MAC addresses as the mode requires, registers an RX handler, enables netpoll if needed, creates per-port option instances, and updates carrier and notifications. Port deletion reverses those steps, disables RX/TX, calls mode leave hooks, removes options, sends port-change events, and frees the port after synchronization.

Transmit starts in `team_xmit()`. It updates per-CPU stats, checks queue override first, then calls the active mode transmit operation. Receive starts in `team_handle_frame()`, resolves the port from the lower dev, validates RX enablement, updates stats, and dispatches to the mode receive operation or passes the skb onward according to the result.

Generic netlink option and port-list handlers lock RTNL, resolve the team by ifindex, serialize option values and port state into nested attributes, apply option setters, mark changes, and multicast change events. Device notifier callbacks react to lower-device unregister, features, link, MTU, address, and name changes.

## Dependencies
The file depends on the network device core, rtnetlink link operations, generic netlink, lower/upper device linking, RX handlers, notifier blocks, per-CPU stats, workqueues, RCU, list and hlist APIs, ethtool, VLAN propagation, netpoll, module aliases, and UAPI team attributes from `linux/if_team.h`.

It also depends on `team_nl.h` for generated netlink policies and ops, and on mode modules using the exported mode and option APIs correctly.

## Integration points
Userspace creates team devices via rtnetlink and configures them via the team generic netlink family `TEAM_GENL_NAME`. Slave management integrates through `ndo_add_slave`, `ndo_del_slave`, and unregister handling. Team modes integrate through `team_mode_register()` and provide transmit, receive, port lifecycle, and option hooks.

The netdevice integration exposes open, stop, transmit, address change, MTU change, VLAN add/remove, ethtool link reporting, header operations, carrier changes, and netpoll. Lower devices integrate through RX handlers, upper/lower links, MAC address programming, promiscuity/multicast propagation, and per-port link state.

## Risks
Port lifetime and mode switching are high risk because RCU readers, RTNL writers, netdevice notifier callbacks, generic netlink handlers, and transmit paths all touch port lists and mode operations. Ordering around RX handler registration, upper links, option instances, and RCU synchronization must remain precise.

Option handling is a userspace ABI. Attribute types, names, per-port indexing, array indexing, change/removed flags, and event generation must remain consistent with `if_team.h` and `team_nl.c`. Mode modules can register options dynamically, so option instance creation and removal must handle partial failures.

Lower-device changes can invalidate team assumptions about MTU, type, header ops, MAC address, features, and queue layout. Queue override and carrier calculations depend on accurate TX/RX enable state and port hashes.

## Test/build signals
Build signals include successful linking of `team_core.o` with generated `team_nl.o`, exported symbol resolution for mode modules, and callback signature compatibility for netdevice, rtnetlink, generic netlink, ethtool, notifier, and netpoll operations.

Runtime tests should cover team creation/removal, mode changes, adding/removing ports, lower-device unregister, link up/down and carrier changes, per-port enable toggles, notify-peers and multicast-rejoin work, MTU and MAC changes, VLAN add/remove propagation, multicast/promiscuous changes, queue override behavior, generic netlink option get/set, port-list events, and traffic through each supported mode.
