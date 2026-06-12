# Research: sources/linux/drivers/infiniband/core/iwpm_msg.c

## Purpose

`iwpm_msg.c` implements the netlink message protocol between the kernel iWARP Port Mapper client and the userspace port mapper daemon. It builds outbound registration and mapping requests, waits for correlated responses, parses inbound callbacks, stores mapped addresses in caller-provided buffers, records remote mapping notifications, and negotiates ABI/version state.

## Important APIs/Data Structures

- Outbound request APIs are `iwpm_register_pid()`, `iwpm_add_mapping()`, `iwpm_add_and_query_mapping()`, and `iwpm_remove_mapping()`.
- Inbound netlink callbacks are `iwpm_register_pid_cb()`, `iwpm_add_mapping_cb()`, `iwpm_add_and_query_mapping_cb()`, `iwpm_remote_info_cb()`, `iwpm_mapping_info_cb()`, `iwpm_ack_mapping_info_cb()`, `iwpm_mapping_error_cb()`, and `iwpm_hello_cb()`.
- Global protocol state includes `iwpm_ulib_version`, `iwpm_user_pid`, `echo_nlmsg_seq`, and the fixed user library name `iWarpPortMapperUser`.
- Request correlation uses `struct iwpm_nlmsg_request` allocated and found through `iwpm_util.c`.
- Message payloads use `struct iwpm_dev_data`, `struct iwpm_sa_data`, `struct iwpm_remote_info`, and `sockaddr_storage`.
- Per-message `nla_policy` tables validate expected netlink attributes.

## Control Flow

`iwpm_register_pid()` multicasts a registration query when the client is not already valid and the daemon is not marked unavailable. It creates an RDMA netlink skb, assigns a fresh sequence, allocates an in-process request, adds device/interface/user-library attributes, multicasts to the IWPM group, then waits on the request semaphore. `iwpm_register_pid_cb()` parses the response, finds the request by echoed sequence, validates device name, library name, and ABI version, records the userspace pid and negotiated version, marks registration valid, completes the request, and wakes the waiter.

`iwpm_add_mapping()` and `iwpm_add_and_query_mapping()` require a valid daemon pid and valid registration. They build unicast netlink requests with local address, optional remote address, and optional flags depending on ABI version. Their callbacks verify that response socket addresses match the request and copy mapped local and remote addresses back into the caller's `iwpm_sa_data`.

`iwpm_remove_mapping()` is fire-and-forget: it sends a remove request to the daemon if a valid pid exists and resets pid state on send failure. Remote info notifications are handled by `iwpm_remote_info_cb()`, which validates address families, allocates an `iwpm_remote_info`, and stores it in the utility-layer remote info hash for later passive connection lookup.

Daemon restart or discovery paths use `iwpm_mapping_info_cb()`, `iwpm_ack_mapping_info_cb()`, and `iwpm_hello_cb()`. Mapping-info requests validate library identity, set registration incomplete, record the pid and echo sequence, and replay local mapinfo records if available. Hello negotiates the ABI version and sends a kernel response.

## Dependencies

This file depends on `iwpm_util.h` helpers for skb creation, netlink parsing, request tracking, registration flags, mapinfo storage, remote info storage, sockaddr comparison, and hello/mapinfo transmission. It also depends on RDMA netlink unicast/multicast helpers and iWARP port-map UAPI attribute definitions.

## Integration Points

- `iwcm.c` calls the outbound APIs while mapping listen and connect addresses.
- The RDMA netlink callback table in `iwcm.c` routes IWPM operations to this file's callback functions.
- `iwpm_util.c` owns the in-process request list, mapping tables, and replay helpers used by these message handlers.
- Userspace `iwpmd` must echo sequence numbers and provide attributes matching the negotiated ABI.

## Risks

- Request completion relies on matching echoed sequence numbers; a missing or malformed response times out in `iwpm_wait_complete_req()`.
- Several paths treat daemon absence as nonfatal by returning zero when no valid pid exists, so callers must handle identity mapping.
- Optional flags are rejected quietly when the userspace ABI is at the minimum version and cannot carry them.
- Global `iwpm_user_pid` and `iwpm_ulib_version` affect all clients using this module.
- Callback validation catches mismatched addresses or families, but errors are often returned through `nlmsg_request->err_code`, not direct callback failure.

## Test/Build Signals

- Build requires IWPM UAPI constants, RDMA netlink, and utility declarations.
- Protocol tests should cover registration success/failure, down-level ABI warning, add mapping, add-and-query mapping, remove mapping send failure, remote info notification, mapping replay after daemon restart, hello negotiation, and asynchronous mapping error completion.
- Timeout tests should verify that missing callbacks free request objects and return an error to synchronous callers.
