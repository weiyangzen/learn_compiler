# Research: sources/linux/drivers/infiniband/hw/mlx4/ah.c

## Purpose
This file builds and queries mlx4 address vectors for InfiniBand and RoCE address handles.

## Important APIs/data structures
- `mlx4_ib_create_ah()` dispatches AH creation between IB and RoCE formats.
- `mlx4_ib_create_ah_slave()` creates an AH for SR-IOV slave/proxy use with explicit SGID index, source MAC, and VLAN.
- `mlx4_ib_query_ah()` decodes a provider AH back into RDMA AH attributes.
- Internal helpers `create_ib_ah()` and `create_iboe_ah()` fill hardware address-vector fields.

## Control flow
InfiniBand AH creation encodes PD/port, path bits, SL, GRH fields, DLID, and static rate adjusted to device capability. RoCE creation requires GRH, copies destination MAC, resolves source MAC/VLAN and real GID index from `sgid_attr` when present, handles multicast DLID requirements, encodes hop limit, traffic class, flow label, SL, and destination GID. Slave creation clones attributes with a supplied SGID index, calls normal creation, clears force-loopback, and overwrites source MAC/VLAN. Query reverses selected fields into `rdma_ah_attr`.

## Dependencies
The file depends on RDMA AH and GID helpers, mlx4 device capability fields, provider PD/AH wrappers from `mlx4_ib.h`, VLAN/source MAC extraction through `rdma_read_gid_l2_fields()`, and mlx4 GID-index translation.

## Integration points
The AH objects created here are used by mlx4 QP send paths outside this file. Slave/proxy AH creation supports SR-IOV management and proxy QPs. Query integrates with RDMA core AH introspection.

## Risks
RoCE creation rejects missing GRH and relies on `sgid_attr` except for the slave helper path. Static-rate fallback loops must remain aligned with `dev->caps.stat_rate_support`. Query reconstructs only fields represented in the hardware AV and sets RoCE DLID to zero.

## Test/build signals
Build validates mlx4 AV layouts and RDMA helper availability. Runtime signals include successful AH creation for IB and RoCE ports, correct VLAN/SMAC resolution for RoCE, and query returning expected DLID/SL/GRH/static-rate values.
