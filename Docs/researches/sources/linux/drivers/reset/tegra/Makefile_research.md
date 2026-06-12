# Research: sources/linux/drivers/reset/tegra/Makefile

## Purpose
Builds the Tegra BPMP reset helper when configured.

## Important APIs/Data Structures
The Makefile maps `CONFIG_RESET_TEGRA_BPMP` to `reset-bpmp.o`.

## Control Flow
Kbuild includes the object when the Kconfig symbol is enabled.

## Dependencies
Depends on `CONFIG_RESET_TEGRA_BPMP`.

## Integration Points
Integrates Tegra BPMP reset support into drivers/reset.

## Risks
No complex build logic is present; unresolved symbols would reflect Kconfig/header dependency mismatches.

## Test/Build Signals
Build validation is successful compilation of `reset-bpmp.o`.
