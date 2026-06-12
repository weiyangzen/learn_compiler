# Research: sources/linux/drivers/clk/samsung/Makefile

## Purpose
This file maps Samsung clock Kconfig symbols to object files. It is the build manifest for `drivers/clk/samsung`, covering generic support objects, many Exynos/Tesla SoC implementations, and the ACPM-backed clock driver.

## Important APIs/data structures
- `obj-$(CONFIG_COMMON_CLK) += clk.o clk-pll.o clk-cpu.o`: common implementation baseline for Samsung clock drivers.
- Symbol-to-object mappings such as `obj-$(CONFIG_EXYNOS_ARM64_COMMON_CLK) += clk-gs101.o`.
- `obj-$(CONFIG_EXYNOS_ACPM_CLK) += clk-acpm.o`: build hook for the ACPM clock driver.
- In Makefile terms, the `obj-*` assignment list is the operative data structure.

## Control flow
- Kbuild evaluates each `CONFIG_*` symbol and conditionally appends matching objects to the directory build.
- Common objects build whenever `CONFIG_COMMON_CLK` is enabled, while SoC files layer on top through their narrower symbols.
- `clk-acpm.o` enters the build only when `CONFIG_EXYNOS_ACPM_CLK` is set by Kconfig.

## Dependencies
- Kbuild and the configuration symbols defined in `sources/linux/drivers/clk/samsung/Kconfig`.
- Source files named by the object list, including `clk-acpm.c`.

## Integration points
- This file is the bridge from Kconfig symbols to compiled driver objects.
- The `EXYNOS_ACPM_CLK` line is the concrete build integration point for the ACPM clock implementation.
- The `EXYNOS_ARM64_COMMON_CLK` grouping shows how multiple ARM64 SoC drivers share one configuration umbrella.

## Risks
- Missing or incorrect `obj-*` lines orphan source files even when Kconfig enables them.
- Overly broad symbol reuse can pull unrelated objects into a build and increase coupling.
- Because this is declarative build wiring, mistakes are only caught when a relevant config is exercised.

## Test/build signals
- Validation is primarily build-based: the right object files should appear in Kbuild output for each config combination.
- `CONFIG_EXYNOS_ACPM_CLK=y/m` should result in `clk-acpm.o` being compiled and linked into the directory archive or module.
- Breakage typically appears as missing symbols, missing objects, or unexpected build omissions.
