# Research: sources/linux/drivers/infiniband/hw/mlx4/Makefile

## Purpose
This Makefile defines the object composition for the mlx4 InfiniBand provider.

## Important APIs/data structures
- `obj-$(CONFIG_MLX4_INFINIBAND) += mlx4_ib.o` connects the provider to Kconfig.
- `mlx4_ib-y` lists `ah.o`, `cq.o`, `doorbell.o`, `mad.o`, `main.o`, `mr.o`, `qp.o`, `srq.o`, `mcg.o`, `cm.o`, `alias_GUID.o`, and `sysfs.o`.

## Control flow
Build control is direct: when `CONFIG_MLX4_INFINIBAND` is enabled, kbuild links all listed objects into `mlx4_ib.o`.

## Dependencies
The linked objects share `mlx4_ib.h` and depend on mlx4 core, RDMA core, MAD/CM/SA services, memory registration, multicast, sysfs, CQ/QP/SRQ resources, and address-handle support.

## Integration points
The listed files form the complete provider object. The files in this work item provide AHs, CQs, doorbells, CM paravirtualization, and alias GUID service, while unlisted implementation details are linked from the other Makefile entries.

## Risks
Adding functionality in a new file requires updating this object list. All listed objects are built under the same symbol, so feature-specific behavior must be capability-gated inside the code.

## Test/build signals
A successful `mlx4_ib.o` link confirms cross-file symbols such as CQ, AH, CM, alias GUID, QP, MR, and sysfs entry points resolve.
