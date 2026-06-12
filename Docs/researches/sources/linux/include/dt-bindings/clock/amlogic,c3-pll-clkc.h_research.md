# Research: sources/linux/include/dt-bindings/clock/amlogic,c3-pll-clkc.h

## Purpose
Defines device-tree clock ID constants for the Amlogic C3 PLL clock controller clock controller.

## Important APIs/Data Structures
IDs cover FCLK 50M/divider outputs, FCLK div2/div2.5/div3/div4/div5/div7, GP0 PLL, HIFI PLL, MCLK PLL, and MCLK0/MCLK1 selector/divider outputs.

## Control Flow
DTS nodes reference these PLL IDs as clock providers or parents for downstream peripheral clocks.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates Amlogic C3 PLL clock controller DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
PLL and divider IDs are ABI; changing them can break parent-clock wiring for audio, CPU, and peripheral domains.

## Test/Build Signals
Build signals are C3 PLL provider table consistency; runtime signals include expected rates from FCLK, GP0, HIFI, and MCLK paths.
