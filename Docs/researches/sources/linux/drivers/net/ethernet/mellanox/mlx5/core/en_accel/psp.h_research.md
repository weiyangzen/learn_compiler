# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp.h

## Purpose
`psp.h` defines the mlx5e PSP offload device context, hardware capability gate, flow-steering lifecycle prototypes, and no-op stubs for builds without PSP support.

## Important APIs/Data Structures
- `struct mlx5e_psp_stats` stores RX/TX PSP packet, byte, drop, auth-fail, and frame-error counters.
- `struct mlx5e_psp` stores the registered `psp_dev`, advertised caps, flow-steering object, TX key count, and TX drop counter.
- `mlx5_is_psp_device()` checks generic PSP support plus AES-GCM-128 encrypt/decrypt PSP crypto capabilities.
- Flow-steering functions initialize/cleanup RX and TX PSP tables.
- `mlx5e_psp_register()`, `mlx5e_psp_unregister()`, `mlx5e_psp_init()`, and `mlx5e_psp_cleanup()` manage the netdev PSP integration.

## Control Flow
With `CONFIG_MLX5_EN_PSP`, callers can initialize PSP after capability checks, register a `psp_dev`, set up RX/TX flow tables, and clean everything up on teardown. Without the config, all lifecycle functions are stubs, capability checks return false, and common mlx5e code can still compile.

## Dependencies
The enabled branch depends on `<net/psp/types.h>`, `en.h`, mlx5 capability macros, PSP crypto capability fields, and implementation files `psp.c` and `psp_rxtx.c`.

## Integration Points
`psp.c` implements the lifecycle and flow-steering functions declared here. TX/RX datapath helpers in `psp_rxtx.h` rely on `priv->psp` initialized through this interface. Netdev registration exposes mlx5e to the kernel PSP subsystem.

## Risks
The capability gate only checks core PSP crypto functions; `mlx5e_psp_init()` in `psp.c` performs additional SWP checksum/LSO checks, so callers must not rely on `mlx5_is_psp_device()` alone. Cleanup warns if TX keys remain. Stub behavior must match normal mlx5e expectations when PSP is disabled.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_MLX5_EN_PSP`. Runtime signals include PSP attaching only when crypto and SWP capabilities are present, TX key count returning to zero on cleanup, RX/TX table setup succeeding, and PSP counters exposed through the registered `psp_dev`.
