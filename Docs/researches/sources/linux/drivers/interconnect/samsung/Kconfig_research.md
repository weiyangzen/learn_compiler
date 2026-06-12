# Research: sources/linux/drivers/interconnect/samsung/Kconfig

## Purpose
This Kconfig fragment defines the Samsung interconnect driver menu entries. It introduces a Samsung interconnect family switch and a generic Exynos interconnect provider option used by Exynos SoC bus/devfreq integration.

## Important APIs/Data Structures
The file defines `CONFIG_INTERCONNECT_SAMSUNG` as a boolean family option and `CONFIG_INTERCONNECT_EXYNOS` as a tristate driver option. `INTERCONNECT_SAMSUNG` depends on `ARCH_EXYNOS || COMPILE_TEST`, while `INTERCONNECT_EXYNOS` depends on `INTERCONNECT_SAMSUNG` and defaults to enabled for `ARCH_EXYNOS`.

## Control Flow
Kconfig evaluation first exposes Samsung interconnect support only for Exynos builds or compile-test builds. If that family option is enabled, `INTERCONNECT_EXYNOS` controls whether the generic Exynos interconnect module is built in, built as a module, or omitted.

## Dependencies
The direct dependencies are architecture selection via `ARCH_EXYNOS`, compile-test coverage via `COMPILE_TEST`, and the parent interconnect Kconfig tree that sources this file. Runtime dependencies are implied by the corresponding driver: Linux interconnect provider APIs and Exynos bus/devfreq devices.

## Integration Points
`CONFIG_INTERCONNECT_EXYNOS` is consumed by the Samsung interconnect Makefile to build `exynos-interconnect.o`. The default `y if ARCH_EXYNOS` makes the driver available for Exynos kernels without requiring explicit user selection when the Samsung family option is active.

## Risks
Because `INTERCONNECT_SAMSUNG` is a bool while `INTERCONNECT_EXYNOS` is tristate, configuration combinations need to remain compatible with the surrounding interconnect core. The help text scopes the driver to generic Exynos SoCs; enabling it for compile testing does not guarantee runtime hardware compatibility.

## Test/Build Signals
Important build signals are Kconfig visibility under Exynos and compile-test configurations, successful selection of `CONFIG_INTERCONNECT_EXYNOS`, and the Makefile producing `exynos-interconnect.o`. Runtime validation is indirect: the platform driver should bind to `exynos-generic-icc` devices created by Exynos bus code.
