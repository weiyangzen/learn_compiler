# Research: sources/linux/drivers/hsi/controllers/Kconfig

## Purpose
This file defines Kconfig selection for HSI controller drivers in this subset. It currently exposes the OMAP SSI hardware driver option.

## Important APIs/Data Structures
- `config OMAP_SSI` is a tristate option for the OMAP SSI controller driver.
- It depends on `HSI`, `OF`, `COMMON_CLK`, and either `ARCH_OMAP3` or `COMPILE_TEST`.
- The help text describes SSI as a legacy HSI variant used between an application engine and cellular modem.

## Control Flow
- Kconfig presents an "HSI controllers" comment and the `OMAP_SSI` option.
- If selected as built-in or module, the corresponding Makefile entry builds the OMAP SSI controller object.
- Dependency evaluation prevents this option from appearing or being enabled without the HSI framework, device tree, common clock support, and a supported architecture or compile-test build.

## Dependencies
- Integrates with the top-level HSI Kconfig through the `HSI` dependency.
- Requires Open Firmware/device-tree data because the driver probes from compatible nodes.
- Requires common clock APIs because the OMAP SSI driver registers clock-rate notifiers and computes SSI divisors.

## Integration Points
- Feeds `CONFIG_OMAP_SSI`, consumed by `drivers/hsi/controllers/Makefile`.
- Enables `omap_ssi_core.c` and `omap_ssi_port.c` as one logical `omap_ssi` driver.
- Constrains the controller implementation to OMAP3 platforms unless the kernel is built for compile coverage.

## Risks
- The architecture dependency is narrow; enabling on non-OMAP platforms requires `COMPILE_TEST` and will not imply runtime hardware availability.
- Because `OF` is required, legacy non-DT board registration alone is not enough to instantiate this controller.
- The help says "If unsure, say N", reflecting that this is specialized legacy modem hardware rather than a generic HSI requirement.

## Test/Build Signals
- `CONFIG_OMAP_SSI=y` links the controller into the kernel; `m` builds it as a module.
- Missing `HSI`, `OF`, or `COMMON_CLK` disables this option in configuration.
- Compile-test builds can catch API drift in the controller without requiring OMAP3 runtime hardware.
