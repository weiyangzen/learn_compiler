# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_dmfs.c

## Purpose
Implements the direct mlx5 flow steering (DMFS) backend for TC connection-tracking flow rules.

## Important APIs and Data Structures
Defines `struct mlx5_ct_fs_dmfs_rule`, embedding `mlx5_ct_fs_rule` and storing the inserted `mlx5_flow_handle` plus `mlx5_flow_attr`. Exports `mlx5_ct_fs_dmfs_ops_get`.

## Control Flow
Init and destroy are no-ops for DMFS. Rule add allocates a wrapper and calls `mlx5_tc_rule_insert`. Delete calls `mlx5_tc_rule_delete` and frees the wrapper. Update inserts a replacement rule first, then deletes the old rule and updates stored handles.

## Dependencies
Includes `en_tc.h`, `en/tc_ct.h`, and `en/tc/ct_fs.h`. Depends on generic mlx5 TC rule insertion/deletion.

## Integration Points
Selected by TC CT code when direct flow steering is the active backend. It satisfies the common `mlx5_ct_fs_ops` contract.

## Risks
Update temporarily has both old and new rules present; insert failure leaves the old rule intact. Attribute ownership remains external, so delete must use the same attr pointer saved at add/update.

## Test/Build Signals
Build checks `mlx5_tc_rule_insert/delete` availability. Runtime signals include CT rule add/delete/update in DMFS mode and debug logs on insertion failure.
