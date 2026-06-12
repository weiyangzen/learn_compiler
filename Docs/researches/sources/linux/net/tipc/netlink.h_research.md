# Research: sources/linux/net/tipc/netlink.h

## Purpose
`netlink.h` is the shared declaration point for TIPC generic netlink family state, common reply context, exported nested attribute policies, and start/stop functions for the v2 and legacy compatibility netlink families.

## Important APIs/data structures
- `tipc_genl_family` is the exported generic netlink v2 family used by reply builders.
- `struct tipc_nl_msg` carries an skb, port ID, and sequence number for subsystem netlink formatters.
- Exported policies include name table, socket, net, link, node, property, bearer, media, UDP, and monitor policies.
- `tipc_netlink_start()` and `tipc_netlink_stop()` register/unregister the v2 family.
- `tipc_netlink_compat_start()` and `tipc_netlink_compat_stop()` register/unregister the legacy compatibility family.

## Control flow
Subsystem dump helpers receive or construct a `tipc_nl_msg`, use `tipc_genl_family` in `genlmsg_put()`, then append nested attributes validated by the policies declared here. Module initialization/exit code calls the start/stop functions for both modern and compatibility interfaces.

## Dependencies
- Includes `<net/netlink.h>` and relies on generic netlink declarations from implementation files.
- Uses kernel `struct sk_buff`, `struct nla_policy`, and generic netlink family types.
- Policy arrays are defined in `netlink.c`.
- Compatibility start/stop are implemented in `netlink_compat.c`.

## Integration points
- Included by subsystem files that emit netlink replies: name table, node, net, link, bearer, socket, monitor, and related modules.
- Compatibility code reuses the v2 family and policies for transcoding/dump parsing.
- The shared `tipc_nl_msg` struct standardizes reply metadata across dump helpers.

## Risks
- Any policy signature change must be reflected in both v2 handlers and legacy compat transcoding.
- `tipc_genl_family` is mutable only during registration; users should treat it as the registered family descriptor.
- Missing start/stop sequencing between v2 and compat families can leave user-visible command families unavailable.

## Test/build signals
- Build failures in this header usually indicate mismatched policy definitions or handler prototypes.
- Module init/exit tests should ensure both netlink families register and unregister cleanly.
- Netlink dump tests indirectly validate the `tipc_nl_msg` reply contract.
