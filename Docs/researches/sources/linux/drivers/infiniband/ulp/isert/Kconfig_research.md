# Research: sources/linux/drivers/infiniband/ulp/isert/Kconfig

## Purpose

`isert/Kconfig` exposes the kernel configuration option for the iSER target driver. It lets the build include iSCSI Extensions for RDMA target support as a tristate module or built-in component when its networking, RDMA address translation, target core, and iSCSI target dependencies are available.

## Important APIs/Data Structures

- `config INFINIBAND_ISERT` is a `tristate` symbol named "iSCSI Extensions for RDMA (iSER) target support".
- Dependencies are `INET`, `INFINIBAND_ADDR_TRANS`, `TARGET_CORE`, and `ISCSI_TARGET`.
- The help text describes support for iSER target operation over InfiniBand fabrics.

## Control Flow

This file has no runtime control flow. At configuration time, the symbol controls whether `ib_isert.o` can be built by the matching Makefile. The dependency expression prevents selection when required core networking, RDMA CM/address translation, target core, or iSCSI target infrastructure is absent.

## Dependencies

The symbol depends directly on Linux networking, RDMA address translation, SCSI target core, and the in-kernel iSCSI target. It integrates with Kbuild through `isert/Makefile`, which maps `CONFIG_INFINIBAND_ISERT` to `ib_isert.o`.

## Integration Points

- Kernel configuration menus expose this option under the InfiniBand/RDMA ULP area.
- `isert/Makefile` consumes the symbol to build the target transport implementation.
- Runtime registration in `ib_isert.c` only exists when this symbol is enabled.

## Risks

- Missing dependencies would produce unresolved symbols in `ib_isert.c`, so the dependency list is the primary build guard.
- The help text says InfiniBand fabrics, while the implementation uses RDMA CM over `RDMA_PS_TCP`, so users may infer a narrower fabric scope than the code path can support.
- As a tristate, module load/unload paths in `ib_isert.c` must remain correct.

## Test/Build Signals

- `CONFIG_INFINIBAND_ISERT=m` should produce `ib_isert.ko`; `=y` should link it into the kernel image.
- Kconfig should hide or disable the symbol when `TARGET_CORE`, `ISCSI_TARGET`, or RDMA address translation support is missing.
- Build validation is tied to the Makefile object mapping and successful compilation of `ib_isert.c`.
