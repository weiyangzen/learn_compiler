# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs.h

## Purpose
Defines the common connection-tracking flow-steering backend interface for DMFS, SMFS, and HMFS implementations.

## Important APIs and Data Structures
Defines `struct mlx5_ct_fs` with netdev, core device, and backend private storage; empty base `struct mlx5_ct_fs_rule`; and `struct mlx5_ct_fs_ops` with init/destroy/add/delete/update callbacks and `priv_size`. Provides `mlx5_ct_fs_priv` and backend ops getters.

## Control Flow
Consumers allocate a `mlx5_ct_fs` with enough private storage for the selected ops, call `init` with CT, CT NAT, and post-CT tables, then add/update/delete CT rules through the ops table before destroy.

## Dependencies
Relies on mlx5 flow table, flow spec, flow attr, and flow rule types from surrounding TC CT code. Backend getters are conditionally compiled for software and hardware steering support.

## Integration Points
Included by `ct_fs_dmfs.c`, `ct_fs_smfs.c`, `ct_fs_hmfs.c`, and TC CT code selecting the steering backend.

## Risks
The private data helper returns storage embedded after `struct mlx5_ct_fs`; allocation size must include the selected `priv_size`. Backend availability depends on kernel config, so callers must handle `NULL` ops getters.

## Test/Build Signals
Build validates conditional backend prototypes. Runtime signals include CT backend selection, successful init, and add/update/delete rule operations through the common ops.
