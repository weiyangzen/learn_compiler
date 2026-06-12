# Research: sources/linux/drivers/infiniband/core/core_priv.h

## Purpose

`core_priv.h` is an internal RDMA core header that shares private declarations across core modules. In this subset it supplies CMA, counters, and CQ code with device, net namespace, cache, security, netlink, restrack, address, RoCE, port attribute, CQ pool, and qkey helper declarations.

## Important APIs/Data Structures

- `RDMA_MAX_PORTS` defines a core-wide maximum combined port count.
- `struct pkey_index_qp_list` groups QPs by PKEY index with a protected list.
- `struct rdma_dev_net` stores RDMA net namespace state: netlink socket, owning net namespace, and namespace ID.
- `rdma_net_to_dev_net` maps a `struct net` to RDMA net namespace data through `rdma_dev_net_id`.
- RoCE netdev enumeration types and functions: `roce_netdev_callback`, `roce_netdev_filter`, `ib_device_get_netdev`, `ib_enum_roce_netdev`, and `ib_enum_all_roce_netdevs`.
- GID/cache functions include GID type parsing/stringification, default GID setting, GID add/delete, RoCE GID management init/cleanup, and cache setup/cleanup/release.
- Conditional cgroup and InfiniBand security declarations provide real functions when enabled and no-op or direct-modify fallbacks otherwise.
- Netlink, address, MAD, SA, device lookup, QP creation, L2 address, RoCE path, port attribute, stats, netns migration, mmap, CQ pool, and privileged qkey helpers are declared for other core files.

## Control Flow

This header is declarative, but it determines how modules select real or stubbed behavior. When cgroup RDMA is disabled, charge/uncharge functions compile to no-ops. When InfiniBand security is disabled, security hooks compile to no-ops or direct driver modify calls. Other declarations let initialization and cleanup order be coordinated by the RDMA core implementation files outside this subset.

## Dependencies

- Linux list, spinlock, cgroup RDMA, and net namespace headers.
- Public RDMA headers for verbs, OPA addressing, MAD, and restrack.
- Local `mad_priv.h` and `restrack.h`.
- Compile-time configuration for `CONFIG_CGROUP_RDMA` and `CONFIG_SECURITY_INFINIBAND`.

## Integration Points

- `cma.c` uses RoCE GID support, GID attr netdev access, L2 address helpers, RoCE route resolution, cached subnet/PKEY/GID-related declarations indirectly through included RDMA APIs, and privileged qkey support through CMA helper paths.
- `cma_configfs.c` uses GID type parse/string helpers.
- `counters.c` uses `ib_get_hw_stats_port` and restrack-related declarations to manage counter statistics and resource tracking.
- `cq.c` uses `ib_cq_pool_cleanup` declaration symmetry and global completion workqueues declared elsewhere through public/core headers.
- Broader RDMA core modules include this header to coordinate init, cleanup, netlink, cache, security, and resource behavior.

## Risks

- Because this is a private umbrella header, unrelated modules can become tightly coupled through it; changing a declaration can break many core files.
- Stub implementations must preserve semantics expected by callers when optional features are disabled.
- Security fallback `ib_security_modify_qp` calls the device modify operation directly; callers must understand that policy enforcement is absent without `CONFIG_SECURITY_INFINIBAND`.
- Namespace and device helper declarations imply lifetime and locking constraints not documented in this header.

## Test/Build Signals

- Build matrix should cover cgroup RDMA and InfiniBand security both enabled and disabled to validate real declarations and inline stubs.
- Compile coverage from CMA, counters, CQ, cache, device, netlink, and security modules catches signature drift.
- Runtime signals are indirect: GID cache setup, RoCE netdev enumeration, netlink operations, security hooks, CQ pool cleanup, and RDMA counter/stat paths should work in configurations that include their providers.
