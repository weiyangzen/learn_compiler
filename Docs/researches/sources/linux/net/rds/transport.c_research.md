# Research: sources/linux/net/rds/transport.c

## Purpose
This file implements the RDS transport registry. It lets transport modules register by type, supports lazy module loading, selects a preferred transport for a local address, releases module references, and gathers transport-specific stats.

## Important APIs and Data Structures
- `rds_trans_modules[]` maps transport type IDs to module names such as `rds_rdma` and `rds_tcp`.
- `transports[RDS_TRANS_COUNT]` stores registered `struct rds_transport` pointers.
- `rds_trans_sem` protects registry reads and writes.
- `rds_trans_register()` and `rds_trans_unregister()` add and remove transports.
- `rds_trans_get_preferred()` chooses loopback or a registered transport that accepts the local address.
- `rds_trans_get()` obtains a specific transport and may call `request_module()`.
- `rds_trans_stats_info_copy()` delegates stats export to registered transports.

## Control Flow
Registration validates the transport name size, takes the write semaphore, and stores the transport if the type slot is empty. Lookup for a preferred transport first special-cases loopback addresses to the loop transport, then scans registered transports under the read semaphore, calls each `laddr_check`, and pins the module owner with `try_module_get()`. Lookup by type retries after `request_module()` when the slot is empty and a module name is known. Stats export unmaps the info iterator, takes the read semaphore, calls each transport's `stats_info_copy`, and tracks total entries.

## Dependencies
The file depends on Linux module APIs, IPv6 helpers, RDS core transport declarations, and the loop transport. Registered transports supply `laddr_check`, optional `stats_info_copy`, owner module, type, and name.

## Integration Points
RDS bind/connect logic uses the preferred transport selection for local addresses. Transport modules such as RDS TCP call `rds_trans_register()` at module init and `rds_trans_unregister()` at exit. Global stats export in `stats.c` calls `rds_trans_stats_info_copy()`.

## Risks
Transport type slots are singletons; duplicate registration logs an error but does not replace the existing transport. Lazy module loading depends on correct names in `rds_trans_modules[]`. `rds_trans_stats_info_copy()` mutates available space as it walks transports, so transport implementations must follow the same count/copy convention.

## Test and Build Signals
Build signals include references to all known transport type constants and module names. Runtime signals include registration/unregistration log messages, successful auto-loading of `rds_tcp` or `rds_rdma`, loopback transport preference for loopback addresses, and transport counters appearing in RDS stats output.
