# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/ecpf.h

## Purpose
Declares ECPF lifecycle and host PF HCA command helpers, with no-op stubs when ECPF support is not enabled.

## Important APIs/Data Structures
- `MLX5_ECPU_BIT_NUM` identifies the embedded CPU bit.
- Public functions include `mlx5_read_embedded_cpu()`, `mlx5_ec_init()`, `mlx5_ec_cleanup()`, `mlx5_cmd_host_pf_enable_hca()`, and `mlx5_cmd_host_pf_disable_hca()`.
- Stub implementations return safe defaults when `CONFIG_MLX5_ESWITCH` is unavailable.

## Control Flow
No standalone execution. Compile-time configuration selects real declarations or inline no-op fallbacks.

## Dependencies
Depends on Linux mlx5 driver headers and `mlx5_core.h`; real implementation also depends on eswitch support.

## Integration Points
Included by core device lifecycle code and `ecpf.c`.

## Risks
Stubs make ECPF operations silently no-op in unsupported builds, which is correct for build coverage but can hide missing Kconfig expectations during porting.

## Test/Build Signals
Compile both with and without eswitch/ECPF support. Runtime signals are only present in supported builds through `ecpf.c`.
