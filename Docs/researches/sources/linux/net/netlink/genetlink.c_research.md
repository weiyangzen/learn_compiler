# Research: sources/linux/net/netlink/genetlink.c

## Purpose
`genetlink.c` implements Generic Netlink: dynamic family registration, command dispatch, multicast group allocation, controller family introspection, policy dumping, per-socket family private storage, and multicast notification helpers.

## Important APIs/data structures
- `genl_register_family()` and `genl_unregister_family()` validate families, allocate IDs, reserve multicast groups, manage socket-private storage, and publish controller events.
- `genlmsg_put()`, `genl_notify()`, and `genlmsg_multicast_allns()` build and send Generic Netlink messages.
- `genl_lock()`, `genl_unlock()`, `genl_op_lock()`, `cb_lock`, and `genl_sk_destructing_cnt` coordinate family registry access, command serialization, dump callbacks, and socket teardown.
- `genl_family_rcv_msg()`, `genl_family_rcv_msg_doit()`, and `genl_family_rcv_msg_dumpit()` validate headers/attributes, check privileges, and invoke family operations.
- `genl_ctrl` is the built-in `nlctrl` controller family, serving `CTRL_CMD_GETFAMILY` and `CTRL_CMD_GETPOLICY`.
- `struct genl_op_iter` normalizes legacy full ops, small ops, and split ops for validation and introspection.

## Control flow
Initialization registers the controller family and the per-net NETLINK_GENERIC kernel socket. Incoming messages reach `genl_rcv()`, which holds `cb_lock`, delegates framing/ACK handling to `netlink_rcv_skb()`, locates the family by `nlmsg_type`, validates namespace visibility and command flags, checks capability requirements, parses attributes, and calls either `doit` or a netlink dump sequence.

Family registration is serialized by `genl_lock_all()`: operation tables are validated, a unique family ID is allocated, multicast groups are assigned in a global bitmap, netlink group capacity is expanded, and controller notifications are multicast. Unregistration removes multicast listeners, removes the family from the IDR, waits for Generic Netlink sockets under destruction, frees socket-private xarray entries, and sends a delete-family event.

Controller flows either dump or return one family description, and `GETPOLICY` builds a policy dump state from command policies before streaming per-operation policy indexes and concrete attribute policies.

## Dependencies
This file depends on `af_netlink.c` kernel-socket creation, multicast groups, dumps, ACK handling, and group clearing. It uses the Generic Netlink public API from `<net/genetlink.h>`, net namespace iteration, xarrays, IDR, rwsems, netlink policy dump helpers from `policy.c`, and capability checks.

## Integration points
Generic Netlink families across the kernel register through this file. Userspace discovers those families through the `nlctrl` controller. `af_netlink.c` calls the release callback and uses `genl_sk_destructing_cnt` to avoid unregister races. Policy advertisement integrates with `policy.c`, and multicast uses each namespace's `net->genl_sock`.

## Risks
Registration and unregister ordering is delicate: callbacks, dumps, socket private state, multicast groups, and namespace sockets must not outlive the family. Split-op validation assumes sorted paired operations. Attribute validation behavior changes around `resv_start_op`, reject-all default policies, and strict/liberal parsing flags. Multicast group IDs include compatibility special cases that must not be reallocated incorrectly.

## Test/build signals
Build signals include Generic Netlink core with controller ops and policy dump support. Runtime signals include family registration/unregistration, module autoload by family name, `CTRL_CMD_GETFAMILY` dump and lookup, `CTRL_CMD_GETPOLICY` output, strict header validation for newer commands, permission failures for admin-only ops/groups, all-namespace multicast delivery, and clean behavior while sockets are released during family unregister.
