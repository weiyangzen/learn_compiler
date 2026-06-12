# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/sample.c

## Purpose
Implements full mlx5e TC sample offload using hardware sampler objects, termination table forwarding to the management vport, restore metadata, and pre/post rule splitting.

## Important APIs and Data Structures
Defines `struct mlx5e_tc_psample`, `struct mlx5e_sampler`, `struct mlx5e_sample_flow`, and `struct mlx5e_sample_restore`. Exports `mlx5e_tc_sample_skb`, `mlx5e_tc_sample_offload`, `mlx5e_tc_sample_unoffload`, `mlx5e_tc_sample_init`, and cleanup. Samplers are shared by sample ratio/default table; restore objects are shared by mapped object ID.

## Control Flow
Init creates a termination table and rule forwarding sampled packets to the manager vport, then initializes sampler and restore hash tables. Offload creates or reuses a post/default path, creates/reuses a sampler object, maps psample metadata to a register object ID, creates restore modify-header and restore rule, then installs a pre-rule forwarding to the sampler object. Unoffload removes the pre-rule first, releases restore mapping, sampler, post rule, attributes, and flow state. `mlx5e_tc_sample_skb` emits sampled packets to psample with truncation metadata.

## Dependencies
Includes skbuff, psample, mapping, post-action, sample action header, modify-header, eswitch, TC, and flow steering headers. Depends on mlx5 general sampler object commands, eswitch vport tables, register mapping pools, restore rules, and psample netlink delivery.

## Integration Points
Consumes parse-time `sample_attr` populated by `tc/act/sample.c`. Integrates with post-action tables when reg_c preservation or decap requires matching by FTE ID rather than replaying the original match in a per-vport table.

## Risks
Delete order is firmware-sensitive and explicitly must not change. Sampler and restore refcounts protect shared objects; leaks or early frees affect multiple flows. Register preservation and decap decide whether the default path uses post-action or per-vport tables.

## Test/Build Signals
Build requires `CONFIG_MLX5_TC_SAMPLE`, psample, mapping, and sampler object support. Runtime signals include sampled packets in psample groups with rate/truncation, sampler object sharing, restore metadata correctness, and clean unoffload under flow deletion.
