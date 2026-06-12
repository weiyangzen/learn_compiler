# Research: sources/linux/drivers/pinctrl/sunplus/Makefile

## Purpose

This Makefile wires the Sunplus pinctrl driver into the kernel build. It builds a composite object named `sppinctrl` when `CONFIG_PINCTRL_SPPCTL` is enabled.

## Important APIs and Data Structures

- `obj-$(CONFIG_PINCTRL_SPPCTL) += sppinctrl.o`: includes the Sunplus driver object in the build according to the Kconfig tristate value.
- `sppinctrl-objs := sppctl.o sppctl_sp7021.o`: declares that the final composite object is linked from the generic driver logic in `sppctl.o` and SP7021 data tables in `sppctl_sp7021.o`.

## Control Flow

Kbuild expands `obj-y` or `obj-m` from `CONFIG_PINCTRL_SPPCTL`. If enabled, it compiles the listed component objects and links them into `sppinctrl.o`, either built-in or as a loadable module depending on the tristate setting. There is no runtime control flow in this file.

## Dependencies

The Makefile depends on the Kconfig symbol defined in the same directory's `Kconfig`. It also assumes that `sppctl.c` and `sppctl_sp7021.c` are present and export/consume the shared symbols declared in `sppctl.h`.

## Integration Points

This file connects configuration to implementation. `sppctl.o` provides platform-driver, GPIO, pinctrl, pinconf, pinmux, and DT parsing logic. `sppctl_sp7021.o` is expected to provide the SP7021 pin/function tables referenced by `sppctl.h`.

## Risks

The composite-object name must remain aligned with Kconfig help text and module expectations. Omitting either object would break linking: `sppctl.o` needs static SoC tables, and the data object needs the core driver to register them. Adding another supported SoC would likely require extending this object list or splitting per-SoC modules carefully.

## Test and Build Signals

Build tests should verify both `CONFIG_PINCTRL_SPPCTL=y` and `CONFIG_PINCTRL_SPPCTL=m`. Successful linking confirms that `sppctl.o` and `sppctl_sp7021.o` resolve their shared symbols, and module builds should produce `sppinctrl.ko`.
