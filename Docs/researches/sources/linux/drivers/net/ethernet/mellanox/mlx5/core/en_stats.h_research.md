# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_stats.h

## Purpose

`en_stats.h` defines the mlx5e statistics data model and group interface used by `en_stats.c` and other mlx5e modules. It provides counter descriptor helpers, stats group declaration macros, public stats update/fill/getter prototypes, software and hardware stats storage structs, representor stats copy helper, and extern declarations for concrete stats groups.

This header is the contract between datapath code that increments counters, stats implementation code that aggregates/fills them, and ethtool/netdev code that exposes them.

## Important APIs and Data Structures

- `struct counter_desc` stores a fixed-size ethtool format string and byte offset.
- `MLX5E_READ_CTR64_CPU`, `MLX5E_READ_CTR64_BE`, `MLX5E_READ_CTR32_CPU`, and `MLX5E_READ_CTR32_BE` read descriptor-offset counters from CPU-endian structs or big-endian firmware buffers.
- `MLX5E_DECLARE_STAT`, `MLX5E_DECLARE_RX_STAT`, `MLX5E_DECLARE_TX_STAT`, `MLX5E_DECLARE_XDPSQ_STAT`, `MLX5E_DECLARE_RQ_XDPSQ_STAT`, `MLX5E_DECLARE_XSKRQ_STAT`, `MLX5E_DECLARE_XSKSQ_STAT`, `MLX5E_DECLARE_CH_STAT`, PTP variants, and QoS variants generate counter names plus offsets.
- `struct mlx5e_stats_grp` defines a stats group vtable: `get_num_stats`, `fill_strings`, `fill_stats`, `update_stats`, and `update_stats_mask`.
- `MLX5E_DECLARE_STATS_GRP_OP_*`, `MLX5E_DECLARE_STATS_GRP`, and `MLX5E_DEFINE_STATS_GRP` standardize group operation and object names.
- `struct mlx5e_sw_stats` is the flattened aggregate software stats object exposed as top-level software counters.
- Hardware storage structs include `mlx5e_qcounter_stats`, `mlx5e_vnic_env_stats`, `mlx5e_vport_stats`, `mlx5e_pport_stats`, and `mlx5e_pcie_stats`.
- Per-datapath structs include `mlx5e_rq_stats`, `mlx5e_sq_stats`, `mlx5e_xdpsq_stats`, `mlx5e_ch_stats`, and `mlx5e_ptp_cq_stats`.
- `struct mlx5e_rep_stats` holds representor/vport-facing counters, and `mlx5e_stats_copy_rep_stats()` maps selected fields into `struct rtnl_link_stats64`.
- `struct mlx5e_stats` groups the main stats storage under `priv->stats`.

## Control Flow

Datapath and subsystem code keep counters in typed structs, usually embedded in per-channel or private driver state. `en_stats.c` defines descriptor arrays whose offsets point into these structs or into firmware output buffers. Fill paths use the `MLX5E_READ_CTR*` macros to load values by descriptor offset and append them to ethtool output.

Stats groups are declared through the macros in this header and defined in implementation files. A profile provides an array of `mlx5e_stats_grp_t` pointers. The generic stats helpers call each group's vtable to count, update, name, and fill counters.

Hardware command/register output buffers are stored in big-endian arrays inside `struct mlx5e_stats`. Helper macros such as `VPORT_COUNTER_GET`, `PPORT_802_3_GET`, `PPORT_2863_GET`, `PPORT_2819_GET`, `PPORT_PHY_STATISTICAL_GET`, `PPORT_PHY_RECOVERY_GET`, `PPORT_PER_PRIO_GET`, `PPORT_ETH_EXT_GET`, `PCIE_PERF_GET`, and `PCIE_PERF_GET64` decode fields from those buffers.

## Dependencies

This header depends on kernel networking types such as `ETH_GSTRING_LEN`, `struct net_device`, `struct rtnl_link_stats64`, and ethtool stats structs through included context. It also depends on mlx5 firmware layout macros and constants used by field getter macros, plus build-time feature macros such as `CONFIG_MLX5_EN_ARFS` and `CONFIG_MLX5_EN_TLS` that add fields to stats structs.

Because it is a shared header, structure layout and conditional fields must remain consistent with descriptor arrays in `en_stats.c` and counter writes in RX/TX/offload code.

## Integration Points

- `en_stats.c` consumes nearly every macro, struct, and prototype in this header.
- RX code increments `struct mlx5e_rq_stats`; TX code increments `struct mlx5e_sq_stats` and `struct mlx5e_xdpsq_stats`; channel/NAPI code increments `struct mlx5e_ch_stats`; PTP code updates PTP stats.
- mlx5e profiles refer to extern stats group objects such as `mlx5e_stats_grp_sw`, `qcnt`, `vport`, `802_3`, `channels`, `ptp`, and offload groups.
- Representor code can use `mlx5e_stats_copy_rep_stats()` to translate mlx5e representor stats into standard rtnl link stats.
- Public prototypes are used by ethtool and netdev operations to update/fill generic stats and retrieve structured pause/FEC/MAC/PHY/RMON/timestamp/link stats.

## Risks

- Descriptor offset macros are type-sensitive. Using the wrong struct type or field name can compile but read unrelated memory if descriptor arrays are wrong.
- Conditional fields under `CONFIG_MLX5_EN_ARFS` and `CONFIG_MLX5_EN_TLS` must match conditional descriptor entries and aggregation code exactly.
- `struct mlx5e_sw_stats` is a flattened aggregation target. Adding per-RQ/SQ counters without updating aggregate structs and descriptor arrays can make counters invisible or misreported.
- Big-endian firmware buffers require the correct read macro. Mixing CPU-endian and big-endian readers produces incorrect values.
- `MLX5E_DEFINE_STATS_GRP` wires operation names by convention; missing any generated operation causes build failures, while mismatched group naming can silently exclude a group from extern use.
- Public stats structs are shared across hot datapath and ethtool paths. Cacheline annotations and field grouping in SQ/XDP stats should be preserved unless performance implications are understood.

## Test and Build Signals

- Compile checks are the strongest first signal because group macros require exact operation names and struct fields.
- Ettool count/string/value tests should catch descriptor-array mismatches for each group that uses these macros.
- Configuration matrix builds should include ARFS and TLS enabled/disabled to validate conditional struct fields and descriptors.
- Runtime checks should confirm `rtnl_link_stats64` copied from `mlx5e_rep_stats` has expected packet/byte/missed-error values.
- Hardware-backed counter tests should verify that big-endian getter macros produce plausible values compared with direct register/command reads.
