# Research: sources/linux/drivers/memory/tegra/Kconfig

## Purpose
This Kconfig fragment defines NVIDIA Tegra memory controller and external memory controller driver symbols.

## Important APIs and Data Structures
The primary symbol is `TEGRA_MC`, a boolean for the common Tegra Memory Controller driver. EMC symbols include `TEGRA20_EMC`, `TEGRA30_EMC`, `TEGRA124_EMC`, hidden `TEGRA210_EMC_TABLE`, and `TEGRA210_EMC`.

## Control Flow
Kconfig exposes `TEGRA_MC` by default on Tegra architectures and allows compile-test builds with common clock support. When `TEGRA_MC` is enabled, individual EMC driver choices become available based on SoC architecture or compile-test conditions. The chosen symbols drive object selection in the Tegra Makefile.

## Dependencies
`TEGRA_MC` depends on Tegra architecture support or compile-test with `COMMON_CLK`, and selects `INTERCONNECT`. EMC drivers depend on their SoC families or compile-test. Tegra20 selects simple-ondemand devfreq, PM devfreq, and DDR support. Tegra30 selects PM OPP and DDR. Tegra124 selects the Tegra124 EMC clock helper on real Tegra builds and PM OPP. Tegra210 EMC selects the hidden timing table symbol.

## Integration Points
The symbols map to common MC and EMC object rules in `sources/linux/drivers/memory/tegra/Makefile`. They also control which SoC data externs and OF match entries in `mc.c` are compiled through architecture config guards.

## Risks
SoC data inclusion for the common MC object is architecture-symbol gated, not just `TEGRA_MC` gated. Compile-test combinations need matching architecture defines for some tables to be present. EMC drivers have different subsystem needs, so a minimal config may expose only the common MC without frequency-scaling support.

## Test and Build Signals
Config tests should verify that `CONFIG_TEGRA_MC` builds `tegra-mc.o`, that each EMC symbol pulls in its expected object, and that selected support libraries such as interconnect, OPP, and devfreq are present. Runtime driver availability follows the configured OF compatibles in `mc.c` and each EMC source file.
