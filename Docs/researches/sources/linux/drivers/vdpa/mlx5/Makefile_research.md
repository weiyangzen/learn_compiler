# Research: sources/linux/drivers/vdpa/mlx5/Makefile

## Purpose
This Makefile builds the mlx5 vDPA network driver and adds the shared core include path needed by the net subdirectory sources.

## Important APIs/data structures
`subdir-ccflags-y` adds `drivers/vdpa/mlx5/core` to the include path. `obj-$(CONFIG_MLX5_VDPA_NET) += mlx5_vdpa.o` declares the final module/object. `mlx5_vdpa-$(CONFIG_MLX5_VDPA_NET)` links `net/mlx5_vnet.o`, `core/resources.o`, `core/mr.o`, and `net/debug.o`.

## Control flow
Kbuild compiles the mlx5 vDPA object only when `CONFIG_MLX5_VDPA_NET` is enabled. The common core files and net/debug files are linked into one object, so the net driver can call shared resource and memory-region helpers directly.

## Dependencies
The Makefile depends on the `MLX5_VDPA_NET` Kconfig symbol, which selects the hidden `MLX5_VDPA` support symbol and depends on `MLX5_CORE`.

## Integration points
This file connects the mlx5 Kconfig option to the files in `core/` and `net/` covered by this work item. The include path lets `net/mlx5_vnet.c` and `net/debug.c` include `mlx5_vdpa.h` without a relative path.

## Risks
Missing any linked object would break symbol resolution: `mlx5_vnet.c` depends on resource helpers from `resources.c`, memory-region helpers from `mr.c`, and debugfs helpers from `debug.c`.

## Test/build signals
Enabling `CONFIG_MLX5_VDPA_NET=m` should produce the `mlx5_vdpa` module. Build logs should include all four component objects.
