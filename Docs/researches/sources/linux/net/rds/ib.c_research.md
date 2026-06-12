# Research: sources/linux/net/rds/ib.c

## Purpose
Implements RDS Infiniband transport registration, IB device discovery/removal, device resource pools, local-address validation, transport callbacks, and RDMA connection info export.

## Important APIs/Data Structures
- `rds_ib_transport` is the `struct rds_transport` implementation for Infiniband.
- `rds_ib_client` registers with the IB core and receives add/remove callbacks.
- `struct rds_ib_device` tracks an IB device, PD, MR pools, address list, connection list, limits, completion-vector load, and refcount.
- `rds_ib_add_one()` creates per-IB-device RDS state and MR pools.
- `rds_ib_remove_one()` shuts down connections and removes device state under RCU.
- `rds_ib_laddr_check()` validates whether an RDS/IB socket may bind a local address.

## Control Flow
RDS/IB init initializes the device list, memory-region subsystem, IB client, sysctls, receive subsystem, transport registry, and info callbacks. When the IB core reports a device, RDS accepts only IB CA devices with memory-management extensions, allocates `rds_ib_device`, protection domain, MR pools, vector-load array, and publishes it in the global list and IB client data. It then triggers queued nodev connections to connect.

On device removal, RDS drops all device connections, clears client data to block new references, removes the device from the RCU list, waits for readers, and releases both list/client references. Local-address checks first use cached IPv4 IPoIB device data if possible, otherwise create an RDMA CM id and try `rdma_bind_addr()`, with extra IPv6 link-local validation.

## Dependencies
Depends on IB verbs, RDMA CM, netdevice/IPv6 address helpers, RDS core transport registry, RDS IB MR/recv/sysctl/stats helpers, and workqueues.

## Integration Points
Transport callbacks point into IB send, receive, CM, RDMA, MR, stats, and lifecycle code. `rds_bind()` uses `laddr_check()`. `connection.c` uses the transport `conn_alloc/free/connect/shutdown` callbacks. Info subsystem exposes RDMA connection data.

## Risks
Device lifetime uses a mix of rwsem, RCU, refcounts, and deferred work. Hot removal can race incoming connections and address checks. Only initial network namespace is supported for RDS/IB. MR pool sizing depends on device limits and module parameters. The local-address check can claim capability through RDMA CM unless node type is verified.

## Test/Build Signals
Build requires `CONFIG_RDS_RDMA`, Infiniband, and address translation. Runtime signals include IB client add/remove, rejection of non-IB or non-FRWR devices, MR pool creation/destruction, address bind validation for IPv4/IPv6/link-local, transport registration/unregistration, info getsockopts, hot-unplug connection drops, and module unload flushing deferred frees.
