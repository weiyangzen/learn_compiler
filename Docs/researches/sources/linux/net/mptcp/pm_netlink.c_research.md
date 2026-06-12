# Research: sources/linux/net/mptcp/pm_netlink.c

## Purpose

`pm_netlink.c` implements the generic-netlink control and event front end for the MPTCP path manager. It parses endpoint/address attributes, routes GET/SET/DUMP requests to the kernel or userspace path-manager backend, registers the `mptcp_genl_family`, and emits multicast MPTCP events for connection, subflow, listener, address-announcement, and removal state changes.

## Important APIs and Data Structures

- `mptcp_pm_parse_addr()` and `mptcp_pm_parse_entry()` convert nested netlink endpoint attributes into `struct mptcp_addr_info` and `struct mptcp_pm_addr_entry`.
- `mptcp_pm_nl_get_addr_doit()` and `mptcp_pm_nl_get_addr_dumpit()` implement single-address lookup and dump operations. A request carrying `MPTCP_PM_ATTR_TOKEN` is delegated to userspace-PM state; otherwise it uses kernel PM state.
- `mptcp_pm_nl_set_flags_doit()` parses a local address entry and dispatches to `mptcp_userspace_pm_set_flags()` or `mptcp_pm_nl_set_flags()`.
- `mptcp_event()`, `mptcp_event_addr_announced()`, `mptcp_event_addr_removed()`, and `mptcp_event_pm_listener()` build multicast event messages.
- `mptcp_userspace_pm_active()` tests whether the event multicast group has listeners.
- `mptcp_genl_family` binds generated netlink ops from `mptcp_pm_gen.h`, multicast groups, and command reservation limits into a registered generic-netlink family.

## Control Flow

Address parsing starts in `mptcp_pm_parse_pm_addr_attr()`: it validates the nested attribute presence, optional address ID, required family when requested, IPv4/IPv6 address payload, port, flags, and interface index. `mptcp_nl_fill_addr()` is the reverse path for responses, serializing a `struct mptcp_pm_addr_entry` into `MPTCP_PM_ATTR_ADDR`.

GET address requests parse the endpoint ID, allocate a reply skb, then call `mptcp_pm_get_addr()`. That helper chooses userspace or kernel lookup based on whether the command has a token. Dump requests follow the same split in `mptcp_pm_dump_addr()`.

Event flow is listener-gated. Each event producer first checks `genl_has_listeners()`, allocates a skb, emits common attributes such as token, family, addresses, ports, local/remote IDs, backup status, interface index, and reset details, then multicasts through `mptcp_nl_mcast_send()`.

## Dependencies

This file depends on `protocol.h` for MPTCP socket, subflow, PM, event, and address types, and on `mptcp_pm_gen.h` for generated generic-netlink policy/op declarations and command/attribute constants. It uses kernel generic-netlink helpers, `nla_*` attribute helpers, socket address fields through `inet_sk()`, and optional IPv6 code under `CONFIG_MPTCP_IPV6`.

It calls kernel-PM and userspace-PM functions declared in `protocol.h`, including `mptcp_pm_nl_get_addr()`, `mptcp_pm_nl_dump_addr()`, `mptcp_pm_nl_set_flags()`, `mptcp_userspace_pm_get_addr()`, `mptcp_userspace_pm_dump_addr()`, and `mptcp_userspace_pm_set_flags()`.

## Integration Points

- Userspace API: this is the visible generic-netlink API for path-manager commands and events.
- Userspace PM: token-bearing commands are routed to per-MPTCP-socket state managed by `pm_userspace.c`.
- Kernel PM: tokenless endpoint commands are routed to the global kernel PM backend.
- Core protocol: `protocol.c` and subflow logic invoke event helpers as connection and subflow states change.
- Listener integration: `mptcp_event_pm_listener()` publishes listener creation/closure events from listen socket transitions.

## Risks

- Attribute validation is split between generated policy and explicit checks. Changes to generated policy or address attributes must preserve the assumptions in `mptcp_pm_parse_pm_addr_attr()`.
- Event construction is best-effort: allocation or attribute-size failures silently drop events after freeing the skb. Consumers must tolerate missed notifications.
- Userspace/kernel PM dispatch hinges on token presence. A malformed or stale token reaches userspace-PM lookup and fails later with extack messages.
- IPv6 handling is compile-time conditional. Any new address-family support must update parser, serializer, and event encoding together.

## Test and Build Signals

- Build signals include successful compilation of generic-netlink family registration and generated `mptcp_pm_nl_ops`/policy references from `mptcp_pm_gen.h`.
- Runtime test signals should cover `ip mptcp endpoint` GET/DUMP/SET flows, userspace-PM token-scoped commands, and multicast event subscribers observing CREATED, ESTABLISHED, SUB_ESTABLISHED, SUB_CLOSED, ANNOUNCED, REMOVED, and listener events.
- IPv6-enabled builds should exercise both `MPTCP_PM_ADDR_ATTR_ADDR4` and `MPTCP_PM_ADDR_ATTR_ADDR6` paths.
