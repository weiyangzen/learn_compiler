# Research: sources/linux/net/dsa/netlink.c

## Purpose
This file registers the DSA rtnetlink link kind and exposes the conduit association of DSA user interfaces through netlink.

## Important APIs and Data Structures
`dsa_policy` validates `IFLA_DSA_CONDUIT` as a `u32` ifindex. `struct rtnl_link_ops dsa_link_ops` defines the `"dsa"` link kind, private size as `sizeof(struct dsa_port)`, the policy, `changelink`, `get_size`, and `fill_info` callbacks, and `netns_refund = true`.

## Control Flow
`dsa_changelink()` checks for `IFLA_DSA_CONDUIT`, resolves the ifindex in the caller's net namespace, and calls `dsa_user_change_conduit()` to migrate the DSA user interface to a new conduit. `dsa_get_size()` reserves space for the conduit attribute. `dsa_fill_info()` writes the current conduit ifindex using `dsa_user_to_conduit()`.

## Dependencies
The file depends on netdevice, rtnetlink, the local netlink header, and DSA user helpers.

## Integration Points
`dsa.c` registers and unregisters `dsa_link_ops` during module init/exit. User space can inspect and modify DSA user netdev conduit association through rtnetlink attributes.

## Risks
Changing conduit association is a disruptive operation handled by `dsa_user_change_conduit()` and the port rollback path. Invalid ifindexes return `-EINVAL`. The private size ties the rtnetlink kind to `struct dsa_port` storage assumptions.

## Test and Build Signals
Build coverage comes from `CONFIG_NET_DSA`. Runtime signals include `ip -d link` showing DSA conduit attributes and successful or rejected netlink conduit changes with extack details from lower layers.
