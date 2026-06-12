# Research: sources/linux/drivers/pmdomain/tegra/Makefile

## Purpose
This Makefile connects the Tegra pmdomain Kconfig symbol to the object implementing BPMP powergates.

## Important APIs/data structures
The key assignment is `obj-$(CONFIG_SOC_TEGRA_POWERGATE_BPMP) += powergate-bpmp.o`.

## Control flow
The kernel build includes `powergate-bpmp.o` when `CONFIG_SOC_TEGRA_POWERGATE_BPMP` is enabled and excludes it otherwise.

## Dependencies
It depends on Kconfig selecting `SOC_TEGRA_POWERGATE_BPMP` only when BPMP and genpd support are available.

## Integration points
The object provides Tegra BPMP powergate initialization used by the Tegra BPMP subsystem and OF genpd consumers.

## Risks
The file is intentionally minimal; risks are limited to symbol/object name drift. If the Kconfig symbol or C filename changes without this line being updated, Tegra powergate support disappears from builds.

## Test/build signals
A configured Tegra BPMP build should compile `drivers/pmdomain/tegra/powergate-bpmp.o`. Non-BPMP builds should skip it cleanly.
