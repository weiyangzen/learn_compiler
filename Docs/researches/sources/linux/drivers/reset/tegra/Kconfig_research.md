# Research: sources/linux/drivers/reset/tegra/Kconfig

## Purpose
Defines the Tegra BPMP reset-controller configuration option.

## Important APIs/Data Structures
`RESET_TEGRA_BPMP` is a bool option visible for compile testing and defaulting to `TEGRA_BPMP`.

## Control Flow
When enabled, the Tegra reset Makefile builds the BPMP reset helper. The symbol is normally selected by BPMP platform support through the default.

## Dependencies
Depends implicitly on Tegra BPMP infrastructure via its default and source-level includes.

## Integration Points
Feeds `drivers/reset/tegra/Makefile`, which compiles `reset-bpmp.o`.

## Risks
The Kconfig entry does not list explicit protocol dependencies; inconsistent configs may rely on surrounding Tegra symbols to avoid compile issues.

## Test/Build Signals
Build signal is enabling `CONFIG_RESET_TEGRA_BPMP` and compiling the BPMP reset object.
