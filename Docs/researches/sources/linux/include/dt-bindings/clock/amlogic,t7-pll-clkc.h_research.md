# Research: sources/linux/include/dt-bindings/clock/amlogic,t7-pll-clkc.h

## Purpose
Defines device-tree clock ID constants for the Amlogic T7 PLL clock controller blocks clock controller.

## Important APIs/Data Structures
IDs are grouped by PLL block: GP0, GP1, HIFI, PCIE, MPLL, HDMI, and MCLK. Several groups intentionally restart numbering at zero because each block is a separate provider namespace.

## Control Flow
DTS nodes for each PLL provider use the local IDs for that block; downstream clock providers use the outputs as parents.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates Amlogic T7 PLL clock controller blocks DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
The repeated zero-based IDs are correct only when scoped to the matching PLL provider. Mixing provider nodes would select the wrong PLL output.

## Test/Build Signals
Build signals are DTS/provider namespace consistency; runtime signals include valid PLL parent rates for PCIe, HDMI, audio, and MPLL paths.
