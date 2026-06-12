# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec_fs.h

## Purpose
`ipsec_fs.h` declares E-Switch-specific IPsec flow-steering helper APIs and provides disabled-config stubs when E-Switch support is absent.

## Important APIs/Data Structures
- RX helpers set create attributes, build status-pass destinations, install metadata modify-header actions, add metadata matches, remove ID mappings, and search mapped IPsec object IDs.
- TX helper sets create attributes for FDB crypto egress.
- `mlx5_esw_ipsec_restore_dest_uplink()` restores TC flow destinations after IPsec changes.
- Forward declarations cover `struct mlx5e_ipsec` and `struct mlx5e_ipsec_sa_entry`.

## Control Flow
The header contains stubs under `!CONFIG_MLX5_ESWITCH`: attr setters and cleanup helpers do nothing, destination/modify/search helpers return `-EINVAL`, and match addition is a no-op.

## Dependencies
- Conditioned on `CONFIG_MLX5_ESWITCH`.
- Full implementation is in `ipsec_fs.c`.
- Relies on IPsec acceleration and mlx5 flow structures being visible to including translation units.

## Integration Points
- Included by mlx5e IPsec flow-steering code to specialize behavior when flows are installed in the E-Switch FDB namespace.
- Allows common IPsec code to compile when E-Switch support is disabled.

## Risks
- Stub return values are generic `-EINVAL`; callers that need to distinguish disabled support from malformed state must add their own feature checks.
- Header declarations rely on types from other included contexts rather than including all defining headers itself.

## Test/Build Signals
- Compile with and without `CONFIG_MLX5_ESWITCH`.
- Runtime tests should verify E-Switch IPsec paths are not called when stubs are active.
