# Research: sources/linux/net/netlink/genetlink.h

## Purpose
`genetlink.h` declares the small private synchronization bridge between AF_NETLINK socket destruction and Generic Netlink family unregistration.

## Important APIs/data structures
- `genl_sk_destructing_cnt` counts NETLINK_GENERIC sockets that have been removed from the netlink table but are still in release/destruction handling.
- `genl_sk_destructing_waitq` lets Generic Netlink unregister wait until those sockets finish release callbacks.

## Control flow
The header has no direct control flow. `af_netlink.c` increments/decrements the counter around NETLINK_GENERIC release, and `genetlink.c` waits on the queue during family unregister before freeing family socket-private state.

## Dependencies
It depends on Linux atomic and wait queue definitions. Its declarations are defined in `genetlink.c` and consumed by `af_netlink.c`.

## Integration points
This file prevents a lifetime gap between the generic netlink socket release path and generic netlink family teardown. It is intentionally private to `net/netlink`.

## Risks
If the counter/wait queue protocol is changed incorrectly, family private socket storage could be freed while a socket release callback is still walking registered families, causing use-after-free or unregister hangs.

## Test/build signals
Builds of `af_netlink.c` and `genetlink.c` validate the declarations. Runtime signals include clean `genl_unregister_family()` under concurrent NETLINK_GENERIC socket close and no waitqueue stalls.
