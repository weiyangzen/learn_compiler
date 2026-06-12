# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_tc.h

## Purpose
This header defines the mlx5e TC offload interface shared by the Ethernet driver, representor code, tunnel/CT helpers, and RX restore path. It exposes flow attributes, metadata register mappings, offload flags, initialization hooks, flower/matchall operations, tunnel encap helpers, and compile-time stubs when TC or E-Switch support is disabled.

## Important APIs/Data Structures
- `struct mlx5_flow_attr` is the central offload descriptor. It stores action bits, TC action cookies, counter and modify-header handles, CT/sample/meter attributes, parser state, chain/prio/destination table data, match levels, tunnel ID, flags, branch attributes, post-action state, and a flexible union for E-Switch or NIC-specific attributes.
- `struct mlx5_nic_flow_attr` stores NIC-only metadata such as flow tag and hairpin destinations.
- `struct mlx5e_tc_update_priv` describes skb restore side effects such as forwarding device and TX forwarding state.
- `struct tunnel_match_key` and `struct tunnel_match_enc_opts` define tunnel metadata used by mapping tables.
- `enum mlx5e_tc_attr_to_reg` and `struct mlx5e_tc_attr_to_reg_mapping` define the logical-to-hardware metadata register contract used by match, rewrite, and restore paths.

## Control Flow
Consumers allocate/init TC tables through `mlx5e_tc_table_alloc/free`, `mlx5e_tc_nic_init/cleanup`, and `mlx5e_tc_esw_init/cleanup`. TC block operations call `mlx5e_setup_tc_block_cb`, which dispatches flower configure/delete/stats or matchall operations implemented in `en_tc.c`.

During rule parsing and action setup, code uses the register helpers to write or match metadata (`mlx5e_tc_match_to_reg_set`, `mlx5e_tc_match_to_reg_match`, `mlx5e_tc_match_to_reg_get_match`). During RX completion processing, `mlx5e_tc_update_skb` or `mlx5e_tc_update_skb_nic` interprets CQE metadata and restores skb state for software continuation.

## Dependencies
The header depends on `net/pkt_cls.h`, mlx5 Ethernet core headers, E-Switch structures, TC CT and tunnel helpers, internal-port and meter interfaces, and representor definitions. Most declarations are gated by `CONFIG_MLX5_ESWITCH` and `CONFIG_MLX5_CLS_ACT`.

## Integration Points
- `en_tc.c` implements the declared operations and metadata mapping array.
- RX/TX completion and representor paths use skb update and forwarding metadata helpers.
- Tunnel encap users take/put encap entries and move flow lists through the APIs declared here.
- Build-time stubs let the wider driver compile without TC action offload or E-Switch support.

## Risks
- `struct mlx5_flow_attr` is shared broadly and includes flexible arrays; callers must allocate it with `NIC_FLOW_ATTR_SZ`, `ESW_FLOW_ATTR_SZ`, or `mlx5_alloc_flow_attr` using the correct namespace.
- Register mapping constants are ABI-like inside the driver; changing offsets or lengths requires synchronized changes in match, modify-header, CT, tunnel, and skb restore code.
- Stub behavior returns success for some init paths and `-EOPNOTSUPP` for setup callbacks, so callers must not assume TC support exists.

## Test/Build Signals
Compile with TC offload enabled and disabled to verify both real declarations and stubs. Build matrix points are `CONFIG_MLX5_ESWITCH=y/n` and `CONFIG_MLX5_CLS_ACT=y/m/n`. Runtime signals include successful flower add/delete/stats, chain metadata restore from CQEs, and no allocation-size warnings around `mlx5_flow_attr` users.
