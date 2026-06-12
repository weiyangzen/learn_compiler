# Research: sources/linux/drivers/infiniband/core/iwpm_util.h

## Purpose

`iwpm_util.h` declares shared data structures, constants, and helper APIs for the kernel iWARP Port Mapper implementation. It is the contract between the message handling layer and the utility/cache layer.

## Important APIs/Data Structures

- Constants include `IWPM_NL_RETRANS`, `IWPM_NL_TIMEOUT`, `IWPM_MAPINFO_SKB_COUNT`, pid sentinel values, and registration bit flags.
- `struct iwpm_nlmsg_request` stores an in-flight netlink request list node, sequence, caller buffer, client id, completion/error state, semaphore, and kref.
- `struct iwpm_mapping_info` stores local and mapped local addresses, client id, and mapping flags in a hash node.
- `struct iwpm_remote_info` stores mapped local, mapped remote, and original remote addresses for passive connection lookup.
- `struct iwpm_admin_data` stores the global netlink sequence counter and per-client registration list.
- The header declares request, mapinfo, remote-info, registration, sockaddr, netlink creation/parsing, debug printing, and hello-response helpers.
- `iwpm_validate_nlmsg_attr()` is an inline helper that rejects missing attributes.

## Control Flow

The header itself does not execute, but it defines the lifecycle expected by `iwpm_msg.c` and `iwpm_util.c`: allocate a netlink request, send a message, wait on the request semaphore, complete it from a callback, and release by kref. It also defines the mapping-cache flow where local mapinfo is retained for daemon replay and remote info is consumed once by a passive connection.

## Dependencies

The header depends on Linux IO, IPv4/IPv6 socket types, spinlocks, kernel helpers, netdevice, delay/workqueue, mutex, jhash, kref, netlink, errno, and RDMA IWPM/RDMA netlink public headers.

## Integration Points

- Included by both `iwpm_msg.c` and `iwpm_util.c`.
- Exposes IWPM utility functions to `iwcm.c` through other included RDMA port-map declarations and message APIs.
- The external `iwpm_ulib_version` declaration lets message and utility code gate ABI-dependent attributes such as mapping flags.

## Risks

- Registration flags are bit masks; checking for undefined registration uses mask semantics and must be applied consistently.
- `iwpm_validate_nlmsg_attr()` expects attributes numbered from 1 to `nla_count - 1`; policy tables must reserve index 0 accordingly.
- `IWPM_MSG_SIZE` is private to the `.c` file, but this header's APIs assume callers can tolerate skb allocation or tailroom failures.
- Global admin and request semantics mean all clients share sequence and registration infrastructure.

## Test/Build Signals

- Build success verifies that UAPI IWPM constants and structures are available.
- Functional validation comes through `iwpm_msg.c` and `iwpm_util.c` tests: request completion, attribute validation, registration state transitions, and mapinfo replay.
