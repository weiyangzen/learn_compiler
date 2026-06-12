# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_ct.h

## Purpose
Declares the mlx5 TC connection-tracking offload interface and the metadata-register layout used to carry CT zone, state, mark, labels, flow-table entry ID, and restore-zone information through hardware flow tables.

## Important APIs/Data Structures
`struct mlx5_ct_attr` is embedded in flow attributes and records CT zone, action bits, netfilter flowtable, label mapping ID, action-miss mapping and cookie, offload state, and owning `mlx5_ct_ft`.

The macros `zone_to_reg_ct`, `ctstate_to_reg_ct`, `mark_to_reg_ct`, `labels_to_reg_ct`, `fteid_to_reg_ct`, `zone_restore_to_reg_ct`, and `nic_zone_restore_to_reg_ct` define hardware metadata fields and bit ranges. `MLX5_CT_ZONE_BITS` and `MLX5_CT_ZONE_MASK` expose zone width. `MLX5_CT_TCP_FLAGS_MASK` documents the TCP flags mask accepted by CT flow validation.

Exported APIs include CT init/cleanup, match add/delete, no-track match injection, action parsing, flow offload/delete, restore flow, and flow-rule validation.

## Control Flow
When `CONFIG_MLX5_TC_CT` is enabled, callers get real declarations implemented by `tc_ct.c`. When disabled, inline stubs reject CT matches/actions with `-EOPNOTSUPP`, make cleanup no-ops, and only allow non-CT flows to proceed. The disabled restore helper returns true only when no zone restore ID was present.

## Dependencies
Includes TC classifier/action headers, mlx5 flow-steering headers, and `en.h`. The real declarations depend on `struct mlx5_flow_attr`, `struct mlx5e_tc_flow`, `struct mlx5_fs_chains`, `struct mlx5e_post_act`, and netfilter `struct nf_flowtable`.

## Integration Points
Used by TC parsing/offload code to attach CT semantics to `mlx5_flow_attr`, by restore paths to recover software conntrack context, and by code that emits register match/set operations. The register mapping macros are part of a shared contract with `tc_ct.c` and mlx5 match-to-register helpers.

## Risks
The register layout is ABI-like inside the driver: changing offsets or widths can break existing CT steering assumptions. The disabled stubs intentionally reject CT usage; callers must handle `NULL` private state and `-EOPNOTSUPP`. Zone width is limited by the mapped register field, so zone truncation must be avoided by masking and validation in implementation code.

## Test/Build Signals
Builds should be checked with `CONFIG_MLX5_TC_CT=y/m` and disabled. Runtime TC tests should confirm that CT actions are rejected cleanly when disabled and that enabled builds can match CT state, mark, labels, and zone using the register mappings.
