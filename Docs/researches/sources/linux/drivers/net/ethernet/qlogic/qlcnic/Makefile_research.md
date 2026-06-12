# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/Makefile

## Purpose

This Makefile defines how the QLogic `qlcnic` Ethernet driver is built inside the kernel tree. It maps `CONFIG_QLCNIC` to the composite `qlcnic.o` module or built-in object and lists the implementation objects that are linked into that driver.

It also gates optional SR-IOV and DCB pieces behind their Kconfig symbols.

## Important APIs and Data Structures

- `obj-$(CONFIG_QLCNIC) := qlcnic.o` declares `qlcnic.o` as the build target controlled by `CONFIG_QLCNIC`.
- `qlcnic-y` lists the baseline object files linked into the driver: hardware support, main probe/remove logic, initialization, ethtool, firmware context management, IO path, sysfs, minidump, 83xx hardware support, 83xx initialization, 83xx vNIC support, and common SR-IOV helpers.
- `qlcnic-$(CONFIG_QLCNIC_SRIOV) += qlcnic_sriov_pf.o` adds PF-specific SR-IOV support only when enabled.
- `qlcnic-$(CONFIG_QLCNIC_DCB) += qlcnic_dcb.o` adds DCB support only when enabled.

## Control Flow

The kernel build system evaluates the `CONFIG_QLCNIC` symbol first. If it is disabled, no `qlcnic.o` target is produced. If it is enabled as built-in or module, kbuild compiles the objects listed by `qlcnic-y` and links them into the composite target.

Optional object selection occurs after the baseline list. Enabling `CONFIG_QLCNIC_SRIOV` extends the composite object with `qlcnic_sriov_pf.o`; enabling `CONFIG_QLCNIC_DCB` extends it with `qlcnic_dcb.o`.

## Dependencies

This Makefile depends on the Linux kbuild composite-object convention. It assumes matching source files exist in the same directory for every listed object, including `qlcnic_83xx_hw.c`, `qlcnic_83xx_init.c`, `qlcnic_83xx_vnic.c`, and the optional `qlcnic_sriov_pf.c` and `qlcnic_dcb.c`.

The file also depends on Kconfig symbols defined outside this Makefile: `CONFIG_QLCNIC`, `CONFIG_QLCNIC_SRIOV`, and `CONFIG_QLCNIC_DCB`.

## Integration Points

- Parent QLogic and networking Makefiles include this directory as part of the kernel driver build.
- `qlcnic.h` and related headers define the cross-object interfaces used by the objects listed here.
- Optional feature integration is compile-time. Code that references SR-IOV PF or DCB symbols must either be in the gated objects or protected by the same configuration model.
- Baseline inclusion of `qlcnic_sriov_common.o` means common SR-IOV abstractions are always part of the driver even when PF-specific support is not linked.

## Risks

- Adding a new source file without adding it to `qlcnic-y` or a gated `qlcnic-*` list leaves its symbols unavailable at link time.
- Moving a symbol between baseline and optional objects can create undefined references under configurations that disable `CONFIG_QLCNIC_SRIOV` or `CONFIG_QLCNIC_DCB`.
- Because 83xx support is always in the baseline object list, compile errors in 83xx files break all `CONFIG_QLCNIC` builds, not only 83xx-specific configurations.
- The Makefile does not express header dependencies directly; stale assumptions about shared declarations surface only during compilation or linking.

## Test and Build Signals

- Build matrix signals should include `CONFIG_QLCNIC=m` and `CONFIG_QLCNIC=y`.
- Optional-feature coverage should build with SR-IOV and DCB both disabled, each enabled independently, and both enabled together.
- A clean link of `qlcnic.o` confirms that all function pointers, exported helpers, optional hooks, and cross-file symbols are present for the selected configuration.
- Modpost and section mismatch warnings are useful signals because this Makefile produces one composite driver object from many implementation units.
