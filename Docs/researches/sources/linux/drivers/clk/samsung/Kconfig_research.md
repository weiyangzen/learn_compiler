# Research: sources/linux/drivers/clk/samsung/Kconfig

## Purpose
This file defines the Kconfig surface for Samsung clock drivers under `drivers/clk/samsung`. It controls which SoC-specific common-clock implementations are built and exposes the ACPM-backed clock driver as a selectable option.

## Important APIs/data structures
- `config COMMON_CLK_SAMSUNG`: umbrella boolean for Samsung Exynos clock-controller support.
- SoC family symbols such as `S3C64XX_COMMON_CLK`, `EXYNOS_4_COMMON_CLK`, `EXYNOS_ARM64_COMMON_CLK`, and `TESLA_FSD_COMMON_CLK`.
- Feature symbols `EXYNOS_AUDSS_CLK_CON`, `EXYNOS_CLKOUT`, and `EXYNOS_ACPM_CLK`.
- Dependency and `select` relationships are the key data structure here; Kconfig symbols act as the build-time API.

## Control flow
- Enabling `COMMON_CLK_SAMSUNG` makes the family-specific symbols meaningful and automatically selects underlying common-clk support for several architectures.
- Selecting a SoC family symbol causes the Makefile to pull in the corresponding driver objects.
- `EXYNOS_ACPM_CLK` is available when `EXYNOS_ACPM_PROTOCOL` is enabled, or during `COMPILE_TEST` without the protocol, which explicitly supports build coverage on non-target systems.

## Dependencies
- Kconfig core, `COMMON_CLK`, OF support, architecture symbols, and the ACPM firmware protocol symbol.
- The build products referenced in `drivers/clk/samsung/Makefile`.

## Integration points
- Directly controls whether `clk-acpm.c` can be built through `CONFIG_EXYNOS_ACPM_CLK`.
- Drives the object-selection logic in `sources/linux/drivers/clk/samsung/Makefile`.
- Couples Samsung clock drivers to architecture selection and firmware protocol availability.

## Risks
- Incorrect dependencies or `select` chains can make drivers unavailable on valid platforms or build on invalid ones.
- The `COMPILE_TEST` allowances are useful for coverage but can hide runtime-only integration problems.
- Help text quality matters because this file is also the user-facing configuration contract.

## Test/build signals
- This file’s main signal is configurability: symbols should appear only under valid dependency sets.
- `COMPILE_TEST` paths are an explicit build signal for catching API drift in drivers such as `clk-acpm.c`.
- Successful `make oldconfig/menuconfig` exposure and downstream object selection are the practical validation points.
