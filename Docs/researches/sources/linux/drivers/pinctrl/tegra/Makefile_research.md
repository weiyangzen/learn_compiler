# Research: sources/linux/drivers/pinctrl/tegra/Makefile

## Purpose
This Makefile maps Tegra pinctrl Kconfig symbols to the object files that implement the shared Tegra pinctrl core, SoC-specific pin tables, and the XUSB pad controller.

## Important APIs/Data Structures
There are no runtime APIs or data structures. The important build rules are `obj-$(CONFIG_PINCTRL_TEGRA) += pinctrl-tegra.o`, one `obj-*` line per Tegra SoC table file, and `obj-$(CONFIG_PINCTRL_TEGRA_XUSB) += pinctrl-tegra-xusb.o`.

## Control Flow
Build flow follows kernel kbuild conventions. When a `CONFIG_PINCTRL_TEGRA*` symbol is set to `y`, the corresponding object is added to the built-in object list for this directory.

Per-SoC objects compile only their data/probe glue, while `pinctrl-tegra.o` is compiled whenever the common Tegra symbol is selected.

## Dependencies
This file depends on the sibling Kconfig fragment to set symbols. The object files depend on Linux pinctrl framework headers and Tegra platform support, but this Makefile only expresses object inclusion.

## Integration Points
The Makefile is the bridge between configuration and compilation. It ensures `pinctrl-tegra114.o` and `pinctrl-tegra124.o` are built when their hidden symbols are selected, and that `pinctrl-tegra-xusb.o` is available for XUSB pad control builds.

## Risks
Kconfig and Makefile symbols must remain synchronized. Adding a Kconfig symbol without an object rule, or adding an object rule without a reachable symbol, creates dead or missing build coverage.

The shared core object is separate from SoC objects. A per-SoC object that calls `tegra_pinctrl_probe()` depends on `CONFIG_PINCTRL_TEGRA` being selected correctly.

## Test/Build Signals
Kernel build output or `make V=1` should show the expected `pinctrl-tegra*.o` objects for enabled symbols.

A link error for `tegra_pinctrl_probe` or `tegra_pinctrl_pm` would indicate the shared core object was not selected with a per-SoC driver.
