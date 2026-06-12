# Research: sources/linux/net/mctp/neigh.c

## Purpose
`neigh.c` implements MCTP neighbour table management: static neighbour add/delete/dump via rtnetlink, lookup by EID/device for output, and namespace-level neighbour list lifecycle.

## Important APIs/Data Structures
- `mctp_neigh_lookup()` resolves an MCTP EID on a specific `mctp_dev` to a hardware address.
- `mctp_neigh_remove_dev()` removes all neighbours tied to a device.
- Internal `struct mctp_neigh` entries contain device reference, EID, source, hardware address bytes, list node, and RCU head.
- RTNL handlers support `RTM_NEWNEIGH`, `RTM_DELNEIGH`, and `RTM_GETNEIGH` under PF_MCTP.

## Control Flow
- New-neighbour netlink parsing requires `NDA_DST` and `NDA_LLADDR`, validates unicast EID and link-layer address length, obtains the MCTP device, and inserts a static neighbour unless duplicate.
- Delete-neighbour parsing requires EID and device, then removes matching static entries.
- Dumps iterate the per-netns RCU neighbour list and emit RTM_NEWNEIGH messages with permanent state for static entries.
- Device removal walks the neighbour list under `neigh_lock`, unlinks matching entries, and frees them via RCU.

## Dependencies
- Uses RTNL netlink parsing/fill helpers, RCU lists, pernet operations, and MCTP device refcount helpers.
- Output path in `route.c` calls `mctp_neigh_lookup()` before building link-layer headers.

## Integration Points
- Userspace configures static MCTP neighbour mappings through rtnetlink.
- `mctp_dst_output()` uses neighbours to map nexthop EIDs to hardware addresses unless direct hardware address data is provided.
- Device teardown in `device.c` calls `mctp_neigh_remove_dev()`.

## Risks
- There are TODOs for immediate RTM_DELNEIGH notifications and richer neighbour state bits.
- Lookup returns `-EHOSTUNREACH`; callers may need to distinguish missing neighbour from other output failures.
- `mctp_neigh_net_exit()` schedules RCU frees without explicitly unlinking in the shown loop, relying on namespace teardown context.

## Test/Build Signals
- KUnit route gateway-output tests populate the neighbour list directly and verify output header creation.
- Runtime netlink errors include missing EID, missing lladdr, invalid EID, and wrong lladdr length.
