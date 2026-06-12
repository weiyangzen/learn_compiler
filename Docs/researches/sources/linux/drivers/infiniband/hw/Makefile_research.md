# Research: sources/linux/drivers/infiniband/hw/Makefile

## Purpose

This Makefile selects which RDMA hardware provider subdirectories are built under `drivers/infiniband/hw` based on kernel configuration symbols. It is the parent build switchboard for multiple vendor drivers, including the new `bng_re/` RoCE driver.

## Important APIs/Data Structures

- Uses Kbuild `obj-$(CONFIG_...) += directory/` assignments.
- Adds `bng_re/` when `CONFIG_INFINIBAND_BNG_RE` is enabled.
- Existing entries cover providers such as `mthca`, `cxgb4`, `efa`, `irdma`, `mana`, `mlx4`, `mlx5`, `ocrdma`, `vmw_pvrdma`, `usnic`, `hfi1`, `hns`, `qedr`, `bnxt_re`, `erdma`, and `ionic`.

## Control Flow

Kbuild evaluates each `obj-$(CONFIG_...)` line. Enabled built-in or module symbols cause the corresponding subdirectory to be descended into; disabled symbols omit that provider from the build.

## Dependencies

The file depends on Kconfig symbols defined elsewhere in the RDMA hardware tree and related vendor subsystems. The `bng_re/` descent depends specifically on `CONFIG_INFINIBAND_BNG_RE`.

## Integration Points

This file integrates provider-specific directories with the RDMA hardware build. The `bng_re/` entry connects the Broadcom next-generation RoCE Kconfig/module files to the broader InfiniBand hardware build.

## Risks

The main risk is configuration mismatch: if a driver Kconfig symbol is renamed, missing, or has incorrect dependencies, Kbuild may skip the intended provider or attempt to descend into an unavailable directory. Ordering is otherwise low-risk because entries are independent provider subdirectories.

## Test/Build Signals

A kernel build with `CONFIG_INFINIBAND_BNG_RE=y` or `m` should descend into `drivers/infiniband/hw/bng_re`. A disabled symbol should omit that directory. Build failures here usually appear as missing-directory, missing-target, or unresolved dependency errors from child Makefiles.
