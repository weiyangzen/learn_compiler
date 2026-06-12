# Research: sources/linux/drivers/clk/keystone/Kconfig

## Purpose
This Kconfig file defines build-time selection for the Keystone and TI SCI/syscon clock drivers. It splits classic Keystone local PSC/PLL support from firmware-mediated TI SCI clocks and syscon-backed gate clocks used on K2 and newer K3 devices.

## Important APIs and data structures
- `COMMON_CLK_KEYSTONE` enables the classic Keystone PLL and PSC gate drivers.
- `TI_SCI_CLK` enables the firmware-backed TI SCI clock provider and depends on `TI_SCI_PROTOCOL`.
- `TI_SCI_CLK_PROBE_FROM_FW` optionally switches the SCI driver from DT-driven discovery to firmware-wide clock enumeration.
- `TI_SYSCON_CLK` enables the regmap/syscon gate-clock driver for K2/K3 SoCs.

## Control flow
- Kconfig dependency checks ensure these drivers are only available for Keystone/K3 or `COMPILE_TEST` builds, with OF required where appropriate.
- Enabling `TI_SCI_CLK_PROBE_FROM_FW` changes runtime discovery strategy in `sci-clk.c`, causing a potentially slower but broader probe path.
- Defaults lean toward Keystone enablement on native architectures while keeping options available for cross-build coverage.

## Dependencies
- Architecture symbols `ARCH_KEYSTONE` and `ARCH_K3`.
- OF support, `TI_SCI_PROTOCOL`, and `COMPILE_TEST`.
- Object mappings in `drivers/clk/keystone/Makefile`.

## Integration points
- Directly controls whether `pll.o`, `gate.o`, `sci-clk.o`, and `syscon-clk.o` are built.
- Encodes the major architectural split between direct local register clock drivers and PM firmware managed clocks.

## Risks
- The help text is short and can understate the behavioral difference between DT-only SCI probing and firmware-wide SCI probing.
- `TI_SCI_CLK_PROBE_FROM_FW` is explicitly a debugging-oriented option and can increase boot time if enabled casually.
- Multiple overlapping clock-provider strategies on TI SoCs raise the risk of configuration combinations that build but do not match the platform’s intended firmware model.

## Test/build signals
- Build signal is correct object selection in `keystone/Makefile`.
- `COMPILE_TEST` support signals that these drivers are expected to keep building outside native TI architectures.
- Runtime correctness depends on matching the configuration to the platform’s real clock-control mechanism.
