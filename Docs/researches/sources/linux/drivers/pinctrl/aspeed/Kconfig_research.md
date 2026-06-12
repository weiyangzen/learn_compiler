# Research: sources/linux/drivers/pinctrl/aspeed/Kconfig

## Purpose

`Kconfig` defines the build-time configuration symbols for Aspeed pin controller support. It separates the common Aspeed pinctrl core symbol from generation-specific G4, G5, and G6 SoC support and declares the kernel subsystems selected by these drivers.

## Important APIs and data structures

- `config PINCTRL_ASPEED` is a hidden boolean selected by generation-specific options. It depends on `(ARCH_ASPEED || COMPILE_TEST) && OF` and selects `MFD_SYSCON`, `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `REGMAP_MMIO`.
- `config PINCTRL_ASPEED_G4` exposes "Aspeed G4 SoC pin control", depends on `(MACH_ASPEED_G4 || COMPILE_TEST) && OF`, and selects `PINCTRL_ASPEED`.
- `config PINCTRL_ASPEED_G5` exposes "Aspeed G5 SoC pin control", depends on `(MACH_ASPEED_G5 || COMPILE_TEST) && OF`, and selects `PINCTRL_ASPEED`.
- `config PINCTRL_ASPEED_G6` exposes "Aspeed G6 SoC pin control", depends on `(MACH_ASPEED_G6 || COMPILE_TEST) && OF`, and selects `PINCTRL_ASPEED`.
- Help text states that GPIO is provided by a separate GPIO driver for all three generations.

## Control flow

This file participates in Kconfig resolution rather than runtime control flow. Selecting a generation-specific symbol pulls in `PINCTRL_ASPEED`, which pulls in the common dependencies needed by the Aspeed pinctrl implementation. If the target machine symbol is not enabled, `COMPILE_TEST` can still expose the option for build coverage as long as OF is available.

## Dependencies

The common dependency is Open Firmware device tree support via `OF`. Native builds depend on `ARCH_ASPEED` for the common symbol and `MACH_ASPEED_G4`, `MACH_ASPEED_G5`, or `MACH_ASPEED_G6` for generation-specific symbols. The selected subsystems indicate that the drivers use syscon/MFD access, pinmux, pinconf, generic pinconf parsing, and MMIO-backed regmap.

## Integration points

This Kconfig file integrates with the parent pinctrl Kconfig menu and with the local Makefile. The common `PINCTRL_ASPEED` symbol controls compilation of shared objects, while `PINCTRL_ASPEED_G4/G5/G6` control generation-specific object files. Platform integration is intentionally pinctrl-only; GPIO support must come from a separate Aspeed GPIO driver.

## Risks

- Because `PINCTRL_ASPEED` is hidden, users must enable a generation-specific symbol; enabling only generic pinctrl infrastructure will not build the Aspeed driver.
- The generation options depend on OF, so non-DT Aspeed configurations cannot select these drivers through this file.
- `COMPILE_TEST` can build the drivers outside native Aspeed targets, so source must avoid architecture-only assumptions not expressed by the dependencies.
- GPIO is explicitly separate; board bring-up needs both pinctrl and the appropriate GPIO driver when GPIO functionality is required.

## Test/build signals

Useful build signals are Kconfig visibility under `MACH_ASPEED_G4`, `MACH_ASPEED_G5`, `MACH_ASPEED_G6`, and `COMPILE_TEST`, plus successful dependency selection of `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `MFD_SYSCON`, and `REGMAP_MMIO`. A configured build should compile the common Aspeed objects whenever any generation-specific option is enabled, and should compile only the selected generation object files.
