# Research: sources/linux/net/tipc/net.h

## Purpose
`net.h` declares the per-network TIPC identity and netlink control API implemented by `net.c`, and exposes the netlink policy for network attributes.

## Important APIs/data structures
- `tipc_nl_net_policy[]` validates `TIPC_NLA_NET` attributes.
- `tipc_net_init()` configures node ID and/or node address.
- `tipc_net_finalize_work()` finalizes deferred address selection from a work item.
- `tipc_net_stop()` leaves network mode and stops TIPC network objects.
- `tipc_nl_net_dump()` and `tipc_nl_net_set()` are generic netlink v2 handlers.
- `__tipc_nl_net_set()` is the lower-level setter used by legacy compatibility translation.
- `tipc_nl_net_addr_legacy_get()` reports legacy address formatting state.

## Control flow
The header establishes a small API boundary: configuration code calls init/finalize/stop, while netlink registration dispatches dump/set/get commands through the exported handlers. The lower-level double-underscore setter lets compatibility code call the same logic while managing its own locking and transcoding.

## Dependencies
- Includes `<net/genetlink.h>` for `struct genl_info`, `struct netlink_callback`, and generic netlink types.
- Uses kernel `struct net`, `struct work_struct`, and `struct sk_buff`.
- Depends on `tipc_nl_net_policy` being defined in `netlink.c`.

## Integration points
- Included by `node.h` and other TIPC subsystems that need network identity operations.
- Netlink v2 operation tables call `tipc_nl_net_dump()`, `tipc_nl_net_set()`, and `tipc_nl_net_addr_legacy_get()`.
- Legacy compat maps old TLV commands to `__tipc_nl_net_set()` and `tipc_nl_net_dump()`.

## Risks
- Callers of `__tipc_nl_net_set()` must supply the expected lock context; the public wrapper handles RTNL.
- API users must understand that `tipc_net_init()` is not idempotent for already configured identity.
- Network policy definition lives in another C file, so changes to accepted attributes must stay synchronized with setter logic.

## Test/build signals
- Build coverage comes from `net.c`, `node.c`, `netlink.c`, and `netlink_compat.c`.
- Netlink command tests should validate the same behavior through both v2 and legacy compatibility paths.
