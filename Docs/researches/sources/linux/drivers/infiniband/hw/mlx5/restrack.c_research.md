# Research: sources/linux/drivers/infiniband/hw/mlx5/restrack.c

## Purpose
`restrack.c` registers mlx5-specific RDMA resource tracking callbacks. It enriches netlink resource dumps with raw firmware resource data, ODP MR statistics, ODP type labels, and mlx5 driver QP subtypes.

## Important APIs/Data Structures
- `mlx5_ib_restrack_init` installs `restrack_ops` into the IB device.
- `restrack_ops` implements `fill_res_cq_entry_raw`, `fill_res_mr_entry`, `fill_res_mr_entry_raw`, `fill_res_qp_entry`, `fill_res_qp_entry_raw`, and `fill_stat_mr_entry`.
- `dump_rsc` and `fill_res_raw` use the mlx5 resource-dump API to read up to `MAX_DUMP_SIZE` bytes of firmware resource data and place it in `RDMA_NLDEV_ATTR_RES_RAW`.
- MR ODP counters are reported through `rdma_nl_stat_hwcounter_entry`.

## Control Flow
- Raw resource callbacks allocate a bounded buffer, call `dump_rsc`, and attach the returned bytes to the netlink skb.
- `dump_rsc` allocates one page, creates an mlx5 resource dump command keyed by segment type and object index, iterates `mlx5_rsc_dump_next`, copies chunks into the output buffer, and tears down the dump command/page.
- ODP MR stat filling first filters out non-ODP MRs, opens a nested hardware-counter netlink table, emits fault/invalidation/prefetch counters, and cancels the nest on size errors.
- Driver QP entry filling maps mlx5 private QP types `REG_UMR`, `DCT`, and `DCI` into a subtype string while reporting the public type as `IB_QPT_DRIVER`.

## Dependencies
- Uses RDMA netlink/restrack APIs, mlx5 resource dump APIs, ODP MR stats in `struct mlx5_ib_mr`, CQ/QP conversion helpers, and Linux netlink attribute helpers.
- Includes `restrack.h` and `mlx5_ib.h` for local device/object definitions.

## Integration Points
- QP types created in `qp.c` become visible as subtype labels through `fill_res_qp_entry`.
- MRs managed by the mlx5 memory subsystem expose raw mkey dumps and ODP counters through this file.
- CQ and QP raw dumps use firmware segment types `MLX5_SGMT_TYPE_PRM_QUERY_CQ`, `MLX5_SGMT_TYPE_PRM_QUERY_QP`, and `MLX5_SGMT_TYPE_PRM_QUERY_MKEY`.

## Risks
- Raw dump size is capped at 1024 bytes; larger firmware resources cause `dump_rsc` to return the command error path and omit data.
- Netlink nest error handling must cancel partially built attributes or produce malformed resource messages.
- The resource dump API returns hardware-specific data, so segment type/key mismatches can expose wrong or empty raw output.
- ODP stat fields are only valid for ODP MRs; filtering must remain correct.

## Test/Build Signals
- Build success verifies the RDMA netlink callback signatures and mlx5 resource dump API availability.
- Runtime checks include `rdma res show`/netlink dumps for MR/CQ/QP raw data, ODP MR counter visibility, and correct subtype labels for REG_UMR, DCT, and DCI QPs.
