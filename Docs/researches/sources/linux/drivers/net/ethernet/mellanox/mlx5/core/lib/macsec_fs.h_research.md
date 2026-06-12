# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/macsec_fs.h

## Purpose
This header defines the public MACsec flow-steering interface for mlx5 MACsec offload when `CONFIG_MLX5_MACSEC` is enabled. It gives callers opaque handles, rule attributes, metadata encoding helpers, action constants, and stats structures.

## Important APIs/Data Structures
The main exported opaque types are `struct mlx5_macsec_fs` and `union mlx5_macsec_rule`. `struct mlx5_macsec_rule_attrs` carries SCI, MACsec object id, association number, and encrypt/decrypt action. `struct mlx5_macsec_stats` carries packet and byte counters for successful and dropped RX/TX MACsec traffic. `enum mlx5_macsec_action` selects encrypt or decrypt.

Key macros encode and decode hardware metadata: `MLX5_MACSEC_METADATA_MARKER`, `MLX5_MACSEC_RX_METADAT_HANDLE`, `mlx5_macsec_fs_set_tx_fs_id`, and `MLX5_MACSEC_TX_METADATA`. `MLX5_MACSEC_NUM_OF_SUPPORTED_INTERFACES` documents the small TX fs_id space.

## Control Flow
Consumers first call `mlx5_macsec_fs_init`, then add rules with `mlx5_macsec_fs_add_rule`, remove them with `mlx5_macsec_fs_del_rule`, query counters through `mlx5_macsec_fs_get_stats_fill` or `mlx5_macsec_fs_get_stats`, and finish with `mlx5_macsec_fs_cleanup`. The header itself does not implement fallbacks outside the `CONFIG_MLX5_MACSEC` guard.

## Dependencies
The header depends on Linux MACsec types such as `sci_t` and `struct macsec_context`, mlx5 core device types, and mlx5 Ethernet WQE metadata constants. The actual definitions are resolved by including this header from mlx5 MACsec-aware code.

## Integration Points
This is the contract between the mlx5 MACsec acceleration layer and the flow-steering implementation in `macsec_fs.c`. RoCE and datapath code use the metadata macros to interpret RX hardware marks and produce TX metadata.

## Risks
Metadata bit layout is a cross-module ABI: changing marker bits, masks, or shifts breaks TX/RX steering and datapath interpretation. The RX handle macro name contains `METADAT`, so external users must use the existing spelling. Because all declarations are inside `CONFIG_MLX5_MACSEC`, callers must keep their own build guards aligned.

## Test/Build Signals
Compile with `CONFIG_MLX5_MACSEC` enabled to verify all declarations resolve. Runtime validation should confirm TX metadata values match flow table matches and RX metadata marker plus handle extraction recovers the expected SA fs_id.
