# Research: sources/linux/drivers/soc/tegra/cbb/Makefile

## Purpose
This Makefile builds the Tegra Control Backbone error handling support when the CBB driver is enabled.

## Important APIs/data structures
Inside `ifdef CONFIG_SOC_TEGRA_CBB`, it builds common `tegra-cbb.o` and conditionally adds `tegra194-cbb.o` for `CONFIG_ARCH_TEGRA_194_SOC` and `tegra234-cbb.o` for `CONFIG_ARCH_TEGRA_234_SOC`.

## Control flow
Kbuild only evaluates the object rules when `CONFIG_SOC_TEGRA_CBB` is set. Architecture symbols then choose the SoC-specific implementation objects.

## Dependencies
The Makefile depends on CBB and architecture symbols from Tegra Kconfig. The SoC-specific files share helpers and types from `tegra-cbb.o` and public Tegra CBB headers.

## Integration points
It is reached through the parent Tegra Makefile. The common object provides helper functions and registration flow used by both Tegra194 and Tegra234 CBB drivers.

## Risks
If `CONFIG_SOC_TEGRA_CBB=m`, the use of `obj-y` inside the conditional should be reviewed with parent directory module behavior; incorrect kbuild linkage could split common and SoC-specific objects unexpectedly. Architecture guards determine which hardware generations get error handling.

## Test/build signals
Build Tegra194 and Tegra234 configurations with CBB enabled. Expected output includes `tegra-cbb.o` plus the matching SoC-specific object, with no unresolved helper references.
