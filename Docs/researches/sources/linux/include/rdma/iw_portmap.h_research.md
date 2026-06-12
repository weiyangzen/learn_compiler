# Research: sources/linux/include/rdma/iw_portmap.h

## Purpose
This header declares the iWARP port mapper interface used to coordinate mapped local/remote socket addresses with a userspace port-mapping daemon through RDMA netlink callbacks.

## Important APIs/Data Structures
It defines buffer size constants, registration/mapping message enums, `struct iwpm_dev_data`, and `struct iwpm_sa_data`. APIs include `iwpm_init`, `iwpm_exit`, `iwpm_valid_pid`, PID registration, add/query/remove mapping functions, netlink callback handlers, remote info lookup, mapinfo create/remove, and `iwpm_hello_cb`.

## Control Flow
Drivers or CM code initialize the mapper, register a daemon PID, add or query local address mappings, request remote mapped address data, and remove mappings when connections close. Netlink callbacks receive daemon responses and update mapping state.

## Dependencies
The header depends on socket address storage and netlink callback types (`sk_buff`, `netlink_callback`). It is conceptually tied to `iw_cm.h` connection addresses and `rdma_netlink.h` transport.

## Integration Points
iWARP CM uses these APIs when address/port mapping is enabled. User-space iWARP port mapper processes communicate via the declared callbacks, while providers store mapped addresses in `iw_cm_id`.

## Risks
Incorrect PID registration or daemon absence can block mapping resolution. Address sizes are fixed for strings and binary storage, so truncation or family mismatches are possible. Mapping add/query/remove must stay synchronized with connection lifetimes to avoid stale port reservations.

## Test/Build Signals
Signals include builds with iWARP port mapper users, netlink callback registration, daemon hello/registration exchanges, add-and-query flows, remote-info lookups, mapping error callbacks, and cleanup on connection teardown.
