# Research: sources/linux/include/dt-bindings/clock/tegra20-car.h

## Purpose
Defines clock IDs for the NVIDIA Tegra20 CAR clock-and-reset controller binding. It gives DTS files symbolic names for peripheral gates, PLL outputs, bus clocks, audio clocks, and legacy SoC clock roots.

## Important APIs/Data Structures
`TEGRA20_CLK_*` macros are the public data structure. The first hardware-gate IDs are arranged to match CAR `CLK_OUT_ENB` bit positions, while later IDs name derived or virtual clocks such as `TEGRA20_CLK_PLL_*`, `TEGRA20_CLK_AUDIO`, `TEGRA20_CLK_PLL_REF`, `TEGRA20_CLK_TWD`, and `TEGRA20_CLK_CLK_MAX`.

## Control Flow
There is no runtime flow in the header. DTS consumers pass these constants as clock specifier cells; the Tegra20 CAR driver decodes the numeric ID and binds it to a registered `struct clk`.

## Dependencies
No includes. It depends on the Tegra20 CAR binding convention and the clock driver preserving the same ID table.

## Integration Points
Used by Tegra20 device trees for UART, SDMMC, I2C, display, host1x, USB, audio, and other consumers. The numbering aligns device-tree identifiers with CAR register bit positions for the first 96 clocks.

## Risks
The bit-position rule makes renumbering particularly dangerous. Some values are skipped to mirror hardware, so adding IDs requires checking both register layout and provider tables. Legacy aliases such as comments for `COP`/`AUDIO` can be misread as interchangeable names.

## Test/Build Signals
Build signals include successful DTS compilation. Runtime signals are clock registration count matching `TEGRA20_CLK_CLK_MAX` and consumer probes failing if a DT clock cell indexes an unregistered CAR clock.
