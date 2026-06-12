# Research: sources/linux/include/rdma/rdma_netlink.h

## Purpose
This header declares the RDMA netlink registration, message construction, unicast/multicast, notification, and link-operation interfaces used by RDMA kernel subsystems.

## Important APIs/Data Structures
Important structures are `rdma_nl_cbs` for netlink command callbacks and `rdma_link_ops` for RDMA link type operations. APIs include `rdma_nl_register`, `rdma_nl_unregister`, `ibnl_put_msg`, `ibnl_put_attr`, `rdma_nl_unicast`, `rdma_nl_unicast_wait`, `rdma_nl_multicast`, `rdma_nl_chk_listeners`, `rdma_nl_notify_event`, `rdma_link_register`, and `rdma_link_unregister`. Module alias macros declare RDMA netlink and link/client providers.

## Control Flow
Subsystems register a callback table for a netlink client index. Handlers build messages with `ibnl_put_msg` and `ibnl_put_attr`, then reply by unicast, waitable unicast, or multicast. Link providers register their type/name operations for RDMA device link management.

## Dependencies
It depends on Linux netlink types, `uapi/rdma/rdma_netlink.h`, and `rdma/ib_verbs.h` for device and link-related enums and objects.

## Integration Points
RDMA device management, counters, resource tracking, iWARP port mapping, and link creation/deletion use this channel to communicate with userspace tools such as iproute2 RDMA commands.

## Risks
Netlink ABI stability matters: client indexes, op numbers, attributes, and module aliases must match UAPI expectations. Missing `RDMA_NL_ADMIN_PERM` on mutating operations can expose privileged changes. Message sizing and attribute construction failures must be handled to avoid truncated dumps.

## Test/Build Signals
Signals include netlink callback registration builds, `rdma` tool dumps and mutations, multicast listener checks, privilege enforcement tests, link add/delete flows, and malformed netlink request handling with `extack` messages.
