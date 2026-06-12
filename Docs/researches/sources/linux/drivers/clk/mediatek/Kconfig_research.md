# Research: sources/linux/drivers/clk/mediatek/Kconfig

## Purpose
This file is the top-level Kconfig catalog for MediaTek clock drivers. It defines the common MediaTek clock framework symbol and then enumerates a large matrix of SoC-level and subsystem-level clock driver options spanning many generations of MediaTek ARM and ARM64 platforms.

## Important APIs and data structures
- `COMMON_CLK_MEDIATEK` is the shared enabling symbol and selects `RESET_CONTROLLER`.
- `COMMON_CLK_MEDIATEK_FHCTL` adds the frequency-hopping/spread-spectrum helper layer.
- The bulk of the file is a large family of `COMMON_CLK_MT*` symbols, often split into a “main/basic clocks” symbol and per-subsystem symbols such as `MMSYS`, `IMGSYS`, `VDECSYS`, `VENCSYS`, `AUDSYS`, `MFGSYS`, and others.
- The file uses both `bool` and `tristate` options depending on platform generation and intended linkage model.

## Control flow
- Kconfig evaluation presents the MediaTek clock menu for native `ARCH_MEDIATEK` builds or `COMPILE_TEST`.
- Selecting a SoC root symbol enables the corresponding subsystem options through dependencies rather than hard `select`s, leaving subsystem granularity under user control in many cases.
- Defaults are architecture-aware and often auto-enable main SoC clock drivers while leaving subsystem drivers as modules or dependent tristates.

## Dependencies
- `ARCH_MEDIATEK`, `ARM`, `ARM64`, and `COMPILE_TEST`.
- Reset-controller support through `COMMON_CLK_MEDIATEK`.
- A very large sibling source set in `drivers/clk/mediatek/` that must stay synchronized with these symbols.

## Integration points
- This file is the configuration entry point for the entire MediaTek clock subtree, not a single SoC.
- It defines the public naming scheme that Makefiles, platform code, and documentation rely on when referring to MediaTek clock blocks.

## Risks
- The file’s size makes synchronization errors likely: adding or renaming a driver requires coordinated updates across Kconfig, Makefiles, and source files.
- Mixed `bool` and `tristate` policy across SoCs can be surprising and may reflect legacy constraints rather than a consistent design rule.
- Subsystem naming is repetitive, so review fatigue can hide dependency mistakes or copy/paste errors.

## Test/build signals
- Build signal is successful menu generation and object selection across a large spread of `COMMON_CLK_MT*` configs, especially under `COMPILE_TEST`.
- Runtime signal is indirect because this file itself does not instantiate clocks; correctness shows up as the right MediaTek clock drivers being available for a given platform.
- Config maintenance quality can be checked by building a representative cross-section of older and newer SoCs plus subsystem modules.
