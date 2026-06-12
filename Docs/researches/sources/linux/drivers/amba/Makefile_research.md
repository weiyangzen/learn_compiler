# Research: sources/linux/drivers/amba/Makefile

## Purpose
This Makefile maps the AMBA-related Kconfig symbols to the concrete objects built for the subsystem.

## Important APIs/Data Structures
- `obj-$(CONFIG_ARM_AMBA) += bus.o` builds the AMBA bus core when AMBA support is enabled.
- `obj-$(CONFIG_TEGRA_AHB) += tegra-ahb.o` adds the Tegra AHB driver when selected.

## Control Flow
There is no runtime logic. The file is the build-time bridge between `drivers/amba/Kconfig` and the corresponding implementation files.

## Dependencies
- `CONFIG_ARM_AMBA` gates `bus.o`.
- `CONFIG_TEGRA_AHB` gates `tegra-ahb.o`.

## Integration Points
- This Makefile determines whether the AMBA bus type exists at runtime and whether Tegra-specific AHB arbitration tuning is compiled in.

## Risks
- Configuration-specific coverage is required because `tegra-ahb.o` depends on the bus core and on Tegra platform expectations even though the Makefile does not enforce those semantics itself.

## Test/Build Signals
- The direct signal is object inclusion under the relevant `.config` combinations.
