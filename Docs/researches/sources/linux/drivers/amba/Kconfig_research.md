# Research: sources/linux/drivers/amba/Kconfig

## Purpose
This Kconfig file defines the top-level AMBA bus enable symbol and the configuration switch for the Tegra AHB driver inside that subsystem.

## Important APIs/Data Structures
- `config ARM_AMBA` is a boolean umbrella option for the AMBA bus code.
- `config TEGRA_AHB` is a boolean option for NVIDIA Tegra AHB configuration support, visible under `COMPILE_TEST` and default-enabled on `ARCH_TEGRA`.

## Control Flow
There is no runtime behavior here. The file controls whether the AMBA bus core and Tegra AHB object files are selectable and compiled.

## Dependencies
- `TEGRA_AHB` is nested under `if ARM_AMBA`, so the Tegra driver depends on AMBA bus support being enabled.
- `COMPILE_TEST` affects prompt visibility for non-Tegra builds; `ARCH_TEGRA` enables the default.

## Integration Points
- The options directly feed `drivers/amba/Makefile`, which selects `bus.o` and `tegra-ahb.o`.
- Kernel configuration tooling and defconfigs use these symbols to include or exclude the subsystem.

## Risks
- Minimal file, but misconfiguration can produce a Tegra AHB driver without the intended default on Tegra builds or omit the AMBA bus entirely.

## Test/Build Signals
- Build coverage should include at least one configuration with `CONFIG_ARM_AMBA=y` and one with `CONFIG_TEGRA_AHB=y` to confirm object selection and prompt/default behavior.
