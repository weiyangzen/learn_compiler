# Research: sources/linux/drivers/infiniband/hw/mlx5/ah.c

## Purpose
`ah.c` implements mlx5 address handle creation and query. It converts RDMA core `rdma_ah_attr` fields into the mlx5 address vector layout used by send paths, with separate handling for InfiniBand and RoCE address handles.

## Important APIs/Data Structures
- `mlx5_ib_create_ah()` is the provider create callback for `struct ib_ah`.
- `mlx5_ib_query_ah()` reconstructs RDMA core AH attributes from a stored mlx5 address vector.
- `create_ib_ah()` fills `struct mlx5_ib_ah` and its embedded address vector.
- `mlx5_ah_get_udp_sport()` derives the RoCE UDP source port from a GRH flow label or device minimum.
- `struct rdma_ah_init_attr`, `struct rdma_ah_attr`, `struct mlx5_ib_ah`, and the address-vector fields `rgid`, `grh_gid_fl`, `hop_limit`, `tclass`, `rmac`, `udp_sport`, `rlid`, and `stat_rate_sl` are the main data carriers.

## Control Flow
Creation rejects RoCE AHs without a GRH. For RoCE userspace AHs, it validates response length and returns the resolved destination MAC address to userspace. The shared creation helper copies GRH fields when present, translates static rate, records RoCE transmit slave information when supplied, copies destination MAC, chooses UDP source port, encodes SL, and sets an ECN bit in traffic class for RoCE UDP encapsulation. InfiniBand AHs instead record DLID, path bits, and a 4-bit SL.

Query clears the output attributes, restores the AH type, decodes the GRH-valid bit and GRH fields from `grh_gid_fl`, copies DGID bytes, restores DLID, static rate, and SL, and returns success.

## Dependencies
The file depends on `mlx5_ib.h`, RDMA AH helper accessors, RoCE GID type information, mlx5 rate translation, mlx5 LAG transmit slave mapping, and RoCE UDP source-port helpers.

## Integration Points
QP send paths and UD/RAW packet work request construction consume the mlx5 address vector populated here. Uverbs AH creation receives the destination MAC response for RoCE. LAG-aware callers can pass `xmit_slave`, which is translated into an mlx5 transmit port. The stored AH state must remain compatible with `mlx5_ib_query_ah()` and any WQE builders that read `struct mlx5_ib_ah`.

## Risks
RoCE requires GRH attributes and a valid `sgid_attr`; missing validation in callers can lead to invalid dereferences or bad address vectors. UDP source-port derivation from the flow label affects RoCEv2 entropy and must match networking expectations. The ECN bit is ORed into traffic class for UDP-encapsulated RoCE and can affect congestion behavior. Query does not restore every RoCE-specific field, such as destination MAC, so callers should not assume a full round trip for all internal address-vector data.

## Test/Build Signals
Build signals include successful compilation with RDMA AH and mlx5 RoCE helpers. Runtime tests should cover InfiniBand AH creation/query, RoCE AH rejection without GRH, userspace RoCE create response length and DMAC copy, flow-label-based UDP source port selection, LAG transmit slave mapping, and send traffic using AHs for IB, RoCE v1, and RoCEv2.
