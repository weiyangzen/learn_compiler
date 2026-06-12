# Research: sources/linux/drivers/fwctl/mlx5/Makefile

## Purpose
- Builds the mlx5 fwctl provider when `CONFIG_FWCTL_MLX5` is enabled.
- Creates the `mlx5_fwctl` module/composite object from `main.o`.

## Important APIs/Data Structures
- Uses `obj-$(CONFIG_FWCTL_MLX5) += mlx5_fwctl.o`.
- Uses `mlx5_fwctl-y += main.o` for the provider source list.

## Control Flow
- kbuild includes this object only for enabled mlx5 fwctl configurations.
- Runtime control flow is implemented in `main.c`.

## Dependencies
- Depends on Kconfig selecting `FWCTL_MLX5`, which depends on `MLX5_CORE`.
- Requires fwctl core symbols at link/load time.

## Integration Points
- Connects the mlx5 auxiliary provider to the fwctl build tree.
- Keeps module naming distinct from the base mlx5 core driver.

## Risks
- Incorrect object naming would prevent provider module generation.
- A source split must be reflected here or new files will not link.

## Test/Build Signals
- `CONFIG_FWCTL_MLX5=m` should build `mlx5_fwctl.ko`.
- Link errors against mlx5 command helpers or FWCTL exports identify build-contract drift.
