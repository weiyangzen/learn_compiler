# Research: sources/linux/drivers/pinctrl/uniphier/Kconfig

## Purpose

This Kconfig file defines the build-time configuration menu for Socionext/UniPhier pinctrl drivers. It provides a parent `PINCTRL_UNIPHIER` switch and per-SoC boolean options for LD4, Pro4, sLD8, Pro5, PXs2, LD6b, LD11, LD20, PXs3, and NX1 pinctrl implementations.

## Important APIs/Data Structures

- `menuconfig PINCTRL_UNIPHIER` is the parent option for the UniPhier pinctrl family.
- Parent dependencies are `ARCH_UNIPHIER || COMPILE_TEST` and `OF && MFD_SYSCON`.
- The parent defaults to `ARCH_UNIPHIER` and selects `PINMUX` plus `GENERIC_PINCONF`.
- Child options are `PINCTRL_UNIPHIER_LD4`, `PINCTRL_UNIPHIER_PRO4`, `PINCTRL_UNIPHIER_SLD8`, `PINCTRL_UNIPHIER_PRO5`, `PINCTRL_UNIPHIER_PXS2`, `PINCTRL_UNIPHIER_LD6B`, `PINCTRL_UNIPHIER_LD11`, `PINCTRL_UNIPHIER_LD20`, `PINCTRL_UNIPHIER_PXS3`, and `PINCTRL_UNIPHIER_NX1`.
- ARM-era child options default to `ARM`; ARM64-era child options default to `ARM64`.

## Control Flow

Kconfig first evaluates whether the parent `PINCTRL_UNIPHIER` menu can be enabled. If enabled, the child SoC options become visible and may be selected according to architecture defaults or explicit configuration. The sibling Makefile then builds the common core object unconditionally within the directory and conditionally builds each SoC object according to these child symbols.

## Dependencies

The parent depends on device tree, syscon MFD support, and either the UniPhier architecture or compile-test mode. The selected `PINMUX` and `GENERIC_PINCONF` symbols reflect that UniPhier drivers provide muxing and generic pin configuration. The child symbols depend implicitly on the parent because they are inside the `if PINCTRL_UNIPHIER` block.

## Integration Points

- Integrates UniPhier pinctrl support into kernel configuration.
- Feeds the local Makefile's `obj-$(CONFIG_PINCTRL_UNIPHIER_*)` rules.
- Connects UniPhier pinctrl with OF-based probing and syscon-backed register access by requiring `OF && MFD_SYSCON`.
- Provides architecture-sensitive defaults so ARM platforms get older SoC drivers and ARM64 platforms get newer SoC drivers by default.

## Risks

- The parent is `bool`, so the common UniPhier pinctrl support is built in rather than module-selectable from this menu.
- Missing `MFD_SYSCON` or OF support disables the whole family.
- A board for one of the SoCs must have the matching child symbol enabled; otherwise its SoC-specific object will not be built.
- Architecture defaults are broad convenience defaults, not proof that a specific board needs every enabled SoC object.

## Test/Build Signals

Build validation should cover `ARCH_UNIPHIER` defaults and `COMPILE_TEST` builds. Enabling the parent should expose all child options and select `PINMUX` and `GENERIC_PINCONF`. Enabling each child symbol should cause the corresponding object line in the Makefile to participate in the build. Runtime validation depends on the matching SoC-specific driver and device tree nodes.
