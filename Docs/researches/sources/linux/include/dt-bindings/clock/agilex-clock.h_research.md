# Research: sources/linux/include/dt-bindings/clock/agilex-clock.h

## Purpose
Defines device-tree clock ID constants for the Intel/Altera Agilex clock controller clock controller.

## Important APIs/Data Structures
IDs cover fixed-rate, PLL, fixed-factor, and gate clocks including MPU, L4, CoreSight, S2F, EMAC, GPIO debounce, NAND, SDMMC, SPI, USB, and `AGILEX_NUM_CLKS`.

## Control Flow
DTS clock specifiers use the constants and the Agilex clock driver maps them to common-clock registrations.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates Intel/Altera Agilex clock controller DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
IDs are ABI and include a gap before `AGILEX_EMAC1_CLK`; provider tables must account for numeric IDs rather than assuming compact groups.

## Test/Build Signals
Build signals include provider table consistency with `AGILEX_NUM_CLKS`; runtime signals include peripherals acquiring Agilex clocks by symbolic ID.
