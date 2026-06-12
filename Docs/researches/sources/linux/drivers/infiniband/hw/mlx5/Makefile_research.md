# Research: sources/linux/drivers/infiniband/hw/mlx5/Makefile

## Purpose
`Makefile` defines the Kbuild object composition for the mlx5 RDMA provider. It maps `CONFIG_MLX5_INFINIBAND` to the aggregate `mlx5_ib.o` object and lists mandatory and optional source objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_MLX5_INFINIBAND) += mlx5_ib.o` gates the whole driver on the Kconfig symbol.
- `mlx5_ib-y` includes core objects such as `ah.o`, `cmd.o`, `cong.o`, `counters.o`, `cq.o`, `main.o`, `mr.o`, `qp.o`, `srq.o`, and `wr.o`.
- Optional additions include `odp.o` for on-demand paging, `ib_rep.o` for eswitch support, `devx.o/qos.o/std_types.o` for user access, and `macsec.o` for MACsec.

## Control Flow
There is no runtime control flow. Kbuild expands the object lists at compile time based on enabled configuration symbols and links the selected objects into `mlx5_ib.o`.

## Dependencies
The file depends on `CONFIG_MLX5_INFINIBAND` from `Kconfig` and optional symbols `CONFIG_INFINIBAND_ON_DEMAND_PAGING`, `CONFIG_MLX5_ESWITCH`, `CONFIG_INFINIBAND_USER_ACCESS`, and `CONFIG_MLX5_MACSEC`. It assumes all listed `.c` files exist in the same directory.

## Integration Points
This is the build integration point for the files covered in this work item: `ah.c`, `cmd.c`, `cong.c`, and `counters.c` are mandatory objects in `mlx5_ib-y`, while `cmd.h` and `counters.h` are included by those and sibling objects.

## Risks
Adding a source file without updating the relevant object list leaves code uncompiled. Moving a feature object between mandatory and optional lists can change ABI availability and build dependencies. Optional symbols must match preprocessor and runtime assumptions in the corresponding source files.

## Test/Build Signals
Build tests with `CONFIG_MLX5_INFINIBAND=y` or `m` should compile and link every mandatory object into `mlx5_ib.o`. Matrix builds should toggle ODP, eswitch, user access, and MACsec symbols to ensure optional object lists are correct.
