# Research: sources/linux/include/dt-bindings/clock/tegra194-clock.h

## Purpose
Provides the Tegra194 clock ID ABI used by device trees and the Tegra BPMP clock provider. It covers CPUs/engines, audio, display, storage, PCIe, QSPI, CAN, memory-controller, and PLL/NAFLL clock domains.

## Important APIs/Data Structures
The file exports a flat `TEGRA194_CLK_*` macro namespace. Representative IDs include `TEGRA194_CLK_ACTMON`, `TEGRA194_CLK_AXI_CBB`, `TEGRA194_CLK_EQOS_*`, `TEGRA194_CLK_NVDISPLAY_*`, `TEGRA194_CLK_SDMMC*`, `TEGRA194_CLK_UPHY_PLL*`, `TEGRA194_CLK_NAFLL_*`, and memory-controller clocks such as `TEGRA194_CLK_EMCSA` through `EMCSD`.

## Control Flow
No code executes here. Device-tree sources include the header, compile clock specifiers into numeric cells, and the runtime clock provider maps those IDs to BPMP firmware clock operations.

## Dependencies
No source-level includes. The dependency is the external contract between Linux device tree, Tegra194 BPMP firmware, and the common clock framework.

## Integration Points
Used by Tegra194 SoC and board DTS files, plus binding examples, to describe clock consumers. It forms the ID side of the provider/consumer integration; actual enable, disable, parent, and rate logic lives outside the header.

## Risks
Changing values is a DT ABI break. Missing low-numbered IDs or intentionally skipped values can be mistaken for free slots. Consumers may compile successfully with a wrong ID but then enable the wrong hardware clock at runtime.

## Test/Build Signals
Build signals are valid preprocessing of DTS includes and no undefined macros. Runtime signals are BPMP/clock-provider lookup success and device probe failures that cite missing or invalid clocks.
