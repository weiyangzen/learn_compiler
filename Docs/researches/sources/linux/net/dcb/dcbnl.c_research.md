# Research: sources/linux/net/dcb/dcbnl.c

## Purpose
`dcbnl.c` implements the rtnetlink interface for Data Center Bridging configuration. It handles legacy CEE and IEEE DCBX get/set/delete commands, stores fallback application and rewrite tables, sends DCB notifications, and exports helper APIs for drivers and other networking code to query DCB application mappings.

## Important APIs/Data Structures
Netlink validation is driven by many `struct nla_policy` arrays: top-level `dcbnl_rtnl_policy`, nested PFC/PG/capability/traffic-class/BCN/app/IEEE/feature policies, and command-specific table parsing. `reply_funcs[]` maps `DCB_CMD_*` commands to RTM_GETDCB or RTM_SETDCB reply builders.

Persistent fallback state is held in `dcb_app_list`, `dcb_rewr_list`, and `dcb_lock`. Entries are `struct dcb_app_type` objects containing a `struct dcb_app`, ifindex, and optional DCBX state. Driver integration is through `struct dcbnl_rtnl_ops` stored on `net_device`.

Exported helper APIs include `dcbnl_ieee_notify()`, `dcbnl_cee_notify()`, `dcb_getapp()`, `dcb_setapp()`, `dcb_ieee_getapp_mask()`, `dcb_getrewr()`, `dcb_setrewr()`, `dcb_delrewr()`, `dcb_ieee_setapp()`, `dcb_ieee_delapp()`, DSCP/PCP mapping helpers, and `dcb_ieee_getapp_default_prio_mask()`.

## Control Flow
`dcbnl_init()` registers a netdevice notifier and RTM_GETDCB/RTM_SETDCB rtnetlink handlers. `dcb_doit()` validates privileges for set operations, parses top-level attributes, finds the target net_device by `DCB_ATTR_IFNAME`, verifies DCB ops, allocates a reply message, dispatches through `reply_funcs[]`, and unicasts the reply.

Legacy handlers get and set state, PFC, priority-group, traffic-class, BCN, app, DCBX, feature, and num-TC attributes by parsing nested attributes and calling driver callbacks. IEEE handlers parse `DCB_ATTR_IEEE` payloads, invoke driver ops for ETS, maxrate, QCN, PFC, buffer, app/rewrite, and app-trust tables, then notify listeners.

`dcbnl_ieee_fill()` and `dcbnl_cee_fill()` build snapshot replies and notifications from driver callbacks plus local app/rewrite lists. `dcbnl_notify()` wraps those fill routines in RTNL multicast messages to `RTNLGRP_DCB`.

Fallback application table helpers take `dcb_lock`, look up per-ifindex entries, add/delete list nodes, and call DCB event notifiers on successful app changes. The netdevice notifier flushes app-list entries for a device on `NETDEV_UNREGISTER`.

## Dependencies
The file depends on rtnetlink, netlink attribute parsing, netdevice lookup and notifier APIs, `linux/dcbnl.h` UAPI definitions, `net/dcbevent.h`, socket namespace access, spinlocks, and driver-provided `struct dcbnl_rtnl_ops`.

## Integration Points
Userspace DCB tools reach this code through RTM_GETDCB and RTM_SETDCB. DCB-capable drivers expose hardware state by populating `netdev->dcbnl_ops`; when a driver omits application callbacks, local fallback lists provide app table behavior. Other kernel users consume exported helpers to map priorities, DSCP values, PCP rewrite entries, and default priorities.

## Risks
The file is a UAPI compatibility surface for old CEE and IEEE encodings, so attribute shape and status-byte replies are ABI-sensitive. App and rewrite list operations are ifindex-based and must be flushed on unregister to avoid stale mappings. Nested netlink builders have many partial-failure paths where missed nest cancellation would corrupt replies. Some source snippets in this copy show duplicated lines or suspicious repeated `continue` statements; those are build signals to verify against compiler output rather than assumptions to silently ignore.

## Test/Build Signals
Build requires DCB UAPI headers and networking rtnetlink support. Useful tests include RTM_GETDCB/RTM_SETDCB privilege checks, malformed nested attributes, IEEE app set/delete, rewrite set/delete, app-trust duplicate rejection, notification multicast, device unregister cleanup, and driver fallback paths with and without individual `dcbnl_ops` callbacks.
