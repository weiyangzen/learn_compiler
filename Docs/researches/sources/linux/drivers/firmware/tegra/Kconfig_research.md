# Research: sources/linux/drivers/firmware/tegra/Kconfig

## Purpose
This Kconfig fragment defines the firmware-driver options for NVIDIA Tegra IVC and BPMP support. It controls whether the inter-VM communication protocol and Boot and Power Management Processor firmware interface are built.

## Important APIs and Data Structures
The important symbols are `TEGRA_IVC` and `TEGRA_BPMP`. `TEGRA_IVC` is a boolean protocol option available for compile testing and dependent on `ARCH_TEGRA`. `TEGRA_BPMP` is a boolean BPMP firmware driver option dependent on `ARCH_TEGRA`, `TEGRA_HSP_MBOX`, and little-endian CPU support; it selects `TEGRA_IVC`.

## Control Flow
There is no runtime control flow. The file contributes menu entries that Kconfig evaluates during configuration. Enabling BPMP pulls in IVC automatically and makes the Makefile build the BPMP object set.

## Dependencies
`TEGRA_IVC` requires Tegra architecture support. `TEGRA_BPMP` requires Tegra architecture, the HSP mailbox driver, and excludes big-endian CPUs. Its help text describes BPMP as firmware that offloads power-management responsibilities and communicates through HSP plus IVC.

## Integration Points
The symbols are consumed by `sources/linux/drivers/firmware/tegra/Makefile`. Other Tegra subsystems rely on `CONFIG_TEGRA_BPMP` for access to BPMP clocks, resets, power domains, thermal, and firmware MRQ services.

## Risks
Because `TEGRA_BPMP` is boolean and built-in in this Makefile path, missing dependencies can remove BPMP support entirely from a Tegra image. The explicit `!CPU_BIG_ENDIAN` dependency documents ABI or memory layout assumptions that should not be relaxed casually.

## Test and Build Signals
Configuration tests should verify that `CONFIG_TEGRA_BPMP=y` selects `CONFIG_TEGRA_IVC=y`, that BPMP is hidden without `TEGRA_HSP_MBOX`, and that compile-test exposure for IVC does not bypass `ARCH_TEGRA`. Build output should include `tegra-bpmp.o` and `ivc.o` when the relevant symbols are enabled.
