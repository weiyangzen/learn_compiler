# Research: sources/linux/net/l2tp/l2tp_netlink.c

## Purpose

`l2tp_netlink.c` implements the L2TP generic netlink management API. It creates, deletes, modifies, gets, and dumps L2TP tunnels and sessions, serializes tunnel/session state and statistics to netlink attributes, multicasts lifecycle notifications, and provides a pseudowire operations registry used by modules such as L2TP ethernet.

## Important APIs and Data Structures

- `l2tp_nl_family` is the generic netlink family named by the L2TP UAPI.
- `l2tp_multicast_group[]` defines the L2TP multicast group for notifications.
- `l2tp_nl_cmd_ops[]` maps pseudowire types to registered `struct l2tp_nl_cmd_ops` callbacks.
- Command handlers include `l2tp_nl_cmd_tunnel_create()`, `l2tp_nl_cmd_tunnel_delete()`, `l2tp_nl_cmd_tunnel_modify()`, `l2tp_nl_cmd_tunnel_get()`, `l2tp_nl_cmd_tunnel_dump()`, `l2tp_nl_cmd_session_create()`, `l2tp_nl_cmd_session_delete()`, `l2tp_nl_cmd_session_modify()`, `l2tp_nl_cmd_session_get()`, and `l2tp_nl_cmd_session_dump()`.
- Serializers `l2tp_nl_tunnel_send()` and `l2tp_nl_session_send()` append IDs, version, encapsulation, addresses, cookies, sequence flags, interface name, IPsec-use flag, and nested stats.
- `l2tp_nl_policy[]` defines attribute types and lengths.
- `l2tp_nl_register_ops()` and `l2tp_nl_unregister_ops()` are exported for pseudowire modules.

## Control Flow

Module init registers the generic netlink family. Commands are declared in `l2tp_nl_ops`; most require `GENL_UNS_ADMIN_PERM`, while `NOOP` is unprivileged. Validation uses the family policy while retaining compatibility flags for non-strict validation.

Tunnel create validates required connection IDs, protocol version, encapsulation type, and either a userspace socket FD or kernel-created tunnel addresses. It calls `l2tp_tunnel_create()`, registers the tunnel in the target namespace, and multicasts a create notification. Tunnel delete/get/modify look up an existing tunnel, notify or serialize state, and drop references. Dumps iterate through core tunnel lookup keys using netlink callback context.

Session create looks up the parent tunnel, validates session IDs and pseudowire type, enforces that L2TPv2 uses PPP pseudowires, parses L2TPv3-only cookies, L2-specific type, interface name, sequence settings, LNS mode, and reorder timeout, optionally autoloads a pseudowire module by alias, then calls the registered pseudowire `session_create()` callback. On success it retrieves the new session and multicasts a create notification. Session delete delegates to the registered pseudowire delete callback when present. Session modify mutates sequence/LNS/reorder flags and recomputes header length when `send_seq` changes.

Get and dump commands serialize tunnel/session state into netlink messages. Notifications allocate a message, fill it with the same serializers, and multicast to all namespaces, treating no-listener `-ESRCH` as success.

## Dependencies

The file depends on generic netlink, L2TP UAPI attributes and command IDs, namespace-aware genl helpers, L2TP core tunnel/session APIs, pseudowire callback registration, UDP/IPv4/IPv6 socket address fields, atomic stats, and optional module autoloading through `request_module()`.

## Integration Points

This is the management-plane entry point for userspace L2TP tools. It integrates with `l2tp_core.c` for tunnel/session lifetime and stats, `l2tp_eth.c` through pseudowire ops for ethernet sessions, PPP pseudowire code outside this listed subset through the same ops table, and `l2tp_ip.c`/`l2tp_ip6.c` through tunnel encapsulation choices and address serialization.

## Risks

Attribute validation and compatibility flags must balance old userspace behavior with safe parsing. Tunnel create has a notable cleanup risk: after `l2tp_tunnel_create()`, failed registration frees the tunnel directly rather than using normal reference teardown, so changes around tunnel allocation/registering must preserve ownership carefully. Pseudowire ops are protected by the genl lock; module autoload temporarily drops and reacquires it, so code must recheck the ops table. Session modification writes session fields directly and relies on existing netlink serialization/locking context. Dump cursors must not leak tunnel or session references when SKB space runs out.

## Test and Build Signals

Build signals include compilation with L2TPv3/netlink support and with IPv6 enabled or disabled. Runtime signals include generic netlink family registration, successful tunnel/session create/delete/get/dump/modify operations, multicast notifications, pseudowire module autoload by `net-l2tp-type-*` alias, correct address/stats/cookie serialization, permission enforcement for admin commands, and clean reference behavior under partial dumps and failed creates.
