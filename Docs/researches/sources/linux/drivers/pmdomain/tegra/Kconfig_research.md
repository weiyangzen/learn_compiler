# Research: sources/linux/drivers/pmdomain/tegra/Kconfig

## Purpose
This Kconfig file enables the Tegra BPMP-backed powergate provider when the required firmware and generic PM domain support are present.

## Important APIs/data structures
The only symbol is `SOC_TEGRA_POWERGATE_BPMP`, a `def_bool y` option that depends on `PM_GENERIC_DOMAINS` and `TEGRA_BPMP`.

## Control flow
There is no runtime control flow. During configuration, the symbol becomes enabled automatically whenever both dependencies are enabled, causing the Tegra pmdomain Makefile to build the BPMP powergate object.

## Dependencies
The dependencies ensure the generic PM domain framework and Tegra BPMP firmware interface are available before compiling the provider.

## Integration points
The symbol feeds `drivers/pmdomain/tegra/Makefile`, which maps it to `powergate-bpmp.o`. Parent Kconfig files include this file as part of the platform pmdomain menu.

## Risks
Because this is `def_bool y`, any dependency mistake can compile the provider into configurations that lack required BPMP symbols. Conversely, missing dependencies would silently omit dynamic Tegra powergate support.

## Test/build signals
The main signal is that `CONFIG_SOC_TEGRA_POWERGATE_BPMP=y` appears only in configs with both `CONFIG_PM_GENERIC_DOMAINS` and `CONFIG_TEGRA_BPMP`, and that `powergate-bpmp.o` is present in the build output.
