# Research: sources/linux/drivers/infiniband/core/addr.c

## Purpose
This file implements RDMA address translation and route/neighbour resolution for IP, RoCE, and InfiniBand address handling. It maps socket addresses and GIDs to source/destination link-layer addresses, network type, hop limit, and asynchronous completion callbacks.

## Important APIs/Data Structures
- `struct addr_req` represents an asynchronous resolution request with source/destination addresses, `rdma_dev_addr`, callback, timeout, delayed work, GID-attribute mode, status, and netlink sequence.
- Global `req_list`, `lock`, and `addr_wq` track pending requests and retries.
- Exported helpers include `rdma_addr_size()`, `rdma_addr_size_in6()`, `rdma_addr_size_kss()`, `rdma_copy_src_l2_addr()`, `rdma_translate_ip()`, `rdma_resolve_ip()`, `rdma_addr_cancel()`, and `rdma_addr_find_l2_eth_by_grh()`.
- Netlink helpers send/handle RDMA LS IP resolve messages when IB gateway resolution requires userspace path assistance.
- Route helpers perform IPv4/IPv6 route lookup, neighbor lookup, source-device selection, and network-type classification.

## Control Flow
`rdma_resolve_ip()` allocates an `addr_req`, copies source/destination addresses, assigns a sequence, and calls `addr_resolve()`. Resolution performs route lookup, fills source L2 address and network type, optionally resolves the destination neighbor, and returns success, retry-needed `-ENODATA`, or an error. Successful or retrying requests are queued on `addr_wq`; `process_one_req()` retries until neighbor data arrives or timeout expires, then invokes the caller callback and removes the request. Netevent neighbor updates reschedule pending requests immediately. Cancellation removes a matching request and synchronously cancels its delayed work.

## Dependencies
The file depends on Linux networking route/neighbour APIs, IPv4 and optional IPv6 routing, netevent notifiers, RDMA core address/GID/cache/SA headers, RDMA netlink, workqueues, spinlocks, RCU, and completions. It is built into `ib_core.o`.

## Integration Points
Connection managers and RoCE code use these exports to derive link-layer addressing before connection setup. `roce_resolve_route_from_path()` integrates SA path records with route validation. `rdma_addr_find_l2_eth_by_grh()` provides a synchronous wrapper for GRH/GID-to-Ethernet DMAC lookup. `addr_init()` and `addr_cleanup()` are core lifecycle hooks that create/destroy the ordered workqueue and netevent notifier.

## Risks
Concurrency is central: requests can be completed, retried, canceled, or rescheduled by netevents, so list ownership and delayed-work cancellation must remain exact. Route and neighbour state can change under RCU, and local-route handling translates loopback routes to real devices. Netlink DGID responses are matched only by sequence and may arrive after cancellation. IPv6 support is conditional, changing behavior for AF_INET6 builds.

## Test/Build Signals
Build with IPv6 enabled and disabled, RDMA core as built-in/module, and address translation users. Runtime tests should cover IPv4, IPv6, local destination, gateway RoCEv2, unresolved neighbor retry, timeout, userspace LS netlink response, cancellation, and net namespace/GID-attribute resolution.
