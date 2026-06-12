# Research: sources/linux/include/linux/mlx5/macsec.h

## Purpose
This header declares the mlx5 MACsec-to-RoCE flow-steering hooks that exist when `CONFIG_MLX5_MACSEC` is enabled. The API coordinates MACsec flow-security objects with RoCE GID-based TX/RX rule lists and security-association rule updates.

## Important APIs/Data Structures
`struct mlx5_macsec_event_data` carries the MACsec flow-steering context, a MACsec device pointer, a flow-security ID, and a TX/RX direction flag. When MACsec support is enabled, the header declares `mlx5_macsec_add_roce_rule()`, `mlx5_macsec_del_roce_rule()`, `mlx5_macsec_add_roce_sa_rules()`, and `mlx5_macsec_del_roce_sa_rules()`.

The rule APIs use opaque `macdev`, `struct mlx5_macsec_fs *macsec_fs`, socket addresses, RoCE GID indexes, flow-security IDs, TX and RX rule lists, and direction flags. The list-head parameters indicate that the caller owns per-GID or per-SA rule tracking lists that these helpers update.

## Control Flow
For a RoCE address/GID that needs MACsec handling, callers add TX and RX RoCE rules with `mlx5_macsec_add_roce_rule()` and later remove them with `mlx5_macsec_del_roce_rule()`. When a MACsec security association is added or removed, callers update direction-specific SA rules with `mlx5_macsec_add_roce_sa_rules()` or `mlx5_macsec_del_roce_sa_rules()`, keyed by the flow-security ID and `is_tx` direction.

## Dependencies
Declarations are gated by `CONFIG_MLX5_MACSEC`; disabled builds expose no data structure or functions from this header. Enabled builds rely on externally declared `struct mlx5_macsec_fs`, `struct sockaddr`, `struct list_head`, `u32`, `u16`, and `bool` from includers or surrounding headers.

## Integration Points
`driver.h` optionally stores `struct mlx5_macsec_fs *macsec_fs` and a MACsec notifier chain in `struct mlx5_core_dev`, and contains capability predicates for MACsec device support and MACsec RoCE support. `fs.h` supplies the flow-steering concepts used behind these declarations, including MACsec namespaces and encrypt/decrypt actions. RDMA/RoCE code can use this header to synchronize GID rules with MACsec offload state.

## Risks
Because the whole API disappears when `CONFIG_MLX5_MACSEC` is disabled, callers must be conditionally compiled or otherwise avoid unresolved references. Rule-list ownership is external and must be synchronized by callers to avoid stale list entries or double deletion. Direction handling is explicit; mixing TX and RX lists or the `is_tx` flag can install security-association rules in the wrong path. Address and GID-index mismatches can leave RoCE traffic unprotected or incorrectly matched.

## Test/Build Signals
Build with `CONFIG_MLX5_MACSEC` enabled and disabled to verify conditional users. Runtime signals include successful RoCE rule creation/removal for MACsec-protected GIDs, correct SA rule updates for both TX and RX directions, balanced list entries after add/delete sequences, and no MACsec RoCE path activation unless the core device capability checks in `driver.h` pass.
