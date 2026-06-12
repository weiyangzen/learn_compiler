# Research: sources/linux/drivers/net/ethernet/qlogic/qede/Makefile

## Purpose

This Makefile defines how the QEDE Ethernet driver object is built inside the Linux kernel tree. It selects the core object when `CONFIG_QEDE` is enabled and conditionally adds DCB and RDMA integration objects based on kernel configuration.

## Important APIs and Data Structures

- `obj-$(CONFIG_QEDE) := qede.o` registers the composite QEDE module or built-in object.
- `qede-y` lists the always-built QEDE components: `qede_main.o`, `qede_fp.o`, `qede_filter.o`, `qede_ethtool.o`, and `qede_ptp.o`.
- `qede-$(CONFIG_DCB) += qede_dcbnl.o` adds DCB netlink operations only when DCB is enabled.
- `qede-$(CONFIG_QED_RDMA) += qede_rdma.o` adds RDMA coupling only when QED RDMA support is enabled.

## Control Flow

Kbuild evaluates the configuration symbols and assembles `qede.o` from the selected object list. Core Ethernet, fastpath, filtering, ethtool, and PTP support are always part of the QEDE object. DCBNL and RDMA code are included only when their feature symbols are active.

## Dependencies

- Depends on Kbuild composite-object syntax.
- Depends on `CONFIG_QEDE` for driver inclusion.
- Optional dependencies are `CONFIG_DCB` for `qede_dcbnl.c` and `CONFIG_QED_RDMA` for `qede_rdma.c`.
- The listed object files depend on QED core headers and exported QED operations, but this file only controls object selection.

## Integration Points

- Kernel build system uses this file from the `drivers/net/ethernet/qlogic/qede` directory.
- `qede_dcbnl.c` is linked only when the prototype guarded by `CONFIG_DCB` in `qede.h` is relevant.
- `qede_rdma.o` integrates with the RDMA-facing fields in `struct qede_dev` and `linux/qed/qede_rdma.h`.
- Ettool, filter, fastpath, main, and PTP objects form the baseline QEDE network driver.

## Risks

- Missing an object in `qede-y` would produce unresolved symbols or silently remove a feature from all builds.
- Optional object gating must match C preprocessor guards; mismatches can cause missing symbols under specific configs.
- Adding new source files requires updating this list or the code will not be linked.

## Test and Build Signals

- `CONFIG_QEDE=y` or `m` should produce `qede.o` from the baseline object list.
- `CONFIG_DCB=y` should include `qede_dcbnl.o`; disabling it should remove DCBNL operations from the build.
- `CONFIG_QED_RDMA=y` should include `qede_rdma.o`.
- Build failures around unresolved `qede_set_dcbnl_ops` or RDMA symbols would indicate configuration/object-list drift.
