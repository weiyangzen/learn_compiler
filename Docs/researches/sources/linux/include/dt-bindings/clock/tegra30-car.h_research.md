# Research: sources/linux/include/dt-bindings/clock/tegra30-car.h

## Purpose
Defines Tegra30 CAR clock identifiers for use in device tree. It extends the Tegra20-style CAR namespace with Tegra30 peripherals, bus clocks, audio muxes, camera pads, and additional PLL-derived clocks.

## Important APIs/Data Structures
The interface is `TEGRA30_CLK_*` macros. The first 130 clocks correspond to CAR enable-bit positions, and later IDs describe reset/derived clocks such as `TEGRA30_CLK_PLL_*`, `TEGRA30_CLK_AUDIO*`, `TEGRA30_CLK_SCLK`, `TEGRA30_CLK_HCLK`, `TEGRA30_CLK_PCLK`, `TEGRA30_CLK_AUDIO*_MUX`, and CSI pad clocks.

## Control Flow
The header has no executable flow. DTS values are preprocessed into numeric cells, then the Tegra30 CAR provider interprets them through its clock registration table.

## Dependencies
No includes. It depends on Tegra30 CAR hardware bit numbering and Linux clock provider definitions matching this header.

## Integration Points
Consumed by Tegra30 SoC/board DTS files and any binding examples for CAR-controlled peripherals. The bit-position section directly ties the DT ABI to CAR register layout.

## Risks
Renumbering breaks DT compatibility. The initial hardware-bit range and later derived-clock range have different semantics, making additions easy to place incorrectly. Consumers with a valid but wrong ID may fail only as a device malfunction.

## Test/Build Signals
Build signals are DTS compile success. Runtime signals are successful `clk_get()` for Tegra30 consumers and provider registration covering all IDs used in DT.
