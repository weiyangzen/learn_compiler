# Research: sources/linux/include/rdma/ib_cache.h

## Purpose
`ib_cache.h` exposes cached RDMA device port data, especially GID, P_Key, LMC, and port-state lookups. It avoids repeated hardware queries for common addressing metadata.

## Important APIs/Data Structures
- GID APIs include `rdma_query_gid()`, `rdma_find_gid()`, `rdma_find_gid_by_port()`, `rdma_find_gid_by_filter()`, `rdma_get_gid_attr()`, `rdma_put_gid_attr()`, and `rdma_hold_gid_attr()`.
- `rdma_read_gid_hw_context()`, `rdma_read_gid_l2_fields()`, and `rdma_read_gid_attr_ndev_rcu()` expose provider, L2, and netdev context associated with a GID attribute.
- P_Key and port cache APIs include `ib_get_cached_pkey()`, `ib_find_cached_pkey()`, `ib_get_cached_lmc()`, and `ib_get_cached_port_state()`.
- `rdma_query_gid_table()` exports GID entries to uverbs-facing structures.

## Control Flow
Consumers request cached records by device, port, and index or by matching GID attributes. Returned `ib_gid_attr` references are explicitly held and later released. Filtered lookup lets callers add transport- or netdev-specific matching without bypassing the cache.

## Dependencies
The header depends on `rdma/ib_verbs.h` for device, GID, port, uverbs GID entry, and port-state types.

## Integration Points
The cache is used by RDMA CM, SA path setup, address-handle initialization, RoCE GID selection, and user verbs queries. It bridges device provider data with network-device-bound GID attributes.

## Risks
Reference management is central: callers that get a GID attribute must release it with `rdma_put_gid_attr()`. RCU restrictions apply to `rdma_read_gid_attr_ndev_rcu()`. P_Key and GID indices are port-scoped and can become stale across port events if callers cache them too long.

## Test/Build Signals
Signals include compiling RDMA core consumers, querying GID/P_Key tables across ports, exercising RoCE netdev-bound GIDs, validating refcount lifetimes, and observing cache refresh after port or netdev changes.
