# Research: sources/linux/drivers/pinctrl/sunplus/Kconfig

## Purpose

This Kconfig file introduces the build-time configuration symbol for the Sunplus SP7021 pinmux and GPIO controller driver. It makes the driver selectable as built-in or module through `PINCTRL_SPPCTL` and documents that the resulting module is named `sppinctrl`.

## Important APIs and Data Structures

- `config PINCTRL_SPPCTL`: tristate symbol controlling whether the Sunplus driver is disabled, built into the kernel, or compiled as a module.
- `depends on SOC_SP7021`: limits visibility to the SP7021 SoC platform.
- `depends on OF && HAS_IOMEM`: requires device-tree support and memory-mapped I/O.
- `select GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, `PINCONF`, `PINMUX`, and `GPIOLIB`: pulls in pinctrl, pinmux, pinconf, and GPIO framework support used by `sppctl.c`.

## Control Flow

Kconfig evaluation determines whether `CONFIG_PINCTRL_SPPCTL` is unset, `y`, or `m`. That symbol is consumed by the Sunplus Makefile to include the `sppinctrl` composite object. There is no runtime flow in this file.

## Dependencies

The file depends on the broader kernel Kconfig hierarchy including this directory from the pinctrl subsystem. It encodes dependencies on SP7021 SoC support, OF, and I/O memory access, and it selects generic pinctrl/GPIO framework features required by the source implementation.

## Integration Points

The key integration point is the `CONFIG_PINCTRL_SPPCTL` symbol used by `drivers/pinctrl/sunplus/Makefile`. Kernel configuration tools expose the prompt `"Sunplus SP7021 PinMux and GPIO driver"` when dependencies are satisfied. The help text links this symbol to the `sppinctrl` module and the combined pinctrl/GPIO behavior implemented by the Sunplus driver.

## Risks

Using `select` forces framework symbols on when this driver is enabled, so missing lower-level dependencies in those frameworks could surface as configuration conflicts elsewhere. If `SOC_SP7021` is too restrictive, test builds for the driver on other architectures may need explicit dependency overrides. If the module name in help text diverges from the Makefile target, users may load or debug the wrong module name.

## Test and Build Signals

Configuration tests should confirm that `PINCTRL_SPPCTL` appears only when `SOC_SP7021`, `OF`, and `HAS_IOMEM` are available. Build signals include `CONFIG_PINCTRL_SPPCTL=y` producing built-in objects and `CONFIG_PINCTRL_SPPCTL=m` producing the documented `sppinctrl` module from `sppctl.o` and `sppctl_sp7021.o`.
