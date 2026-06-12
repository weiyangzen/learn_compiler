# Research: sources/linux/include/dt-bindings/clock/amlogic,c3-scmi-clkc.h

## Purpose
Defines device-tree clock ID constants for the Amlogic C3 SCMI clock controller clock controller.

## Important APIs/Data Structures
IDs cover SCMI-exposed oscillator and derived clocks including DDR, top, USB, MIPI/ISP/VOUT, MCLK, ETH, OSC, SYS, AXI, CPU, fixed PLL, GP1, and div16 clocks.

## Control Flow
DTS SCMI clock consumers pass these IDs to the firmware-mediated SCMI clock provider.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates Amlogic C3 SCMI clock controller DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
Because firmware owns the clock service, the numeric IDs must match SCMI firmware tables as well as Linux DT bindings.

## Test/Build Signals
Build signals are DTS inclusion; runtime signals include SCMI clock get/rate operations succeeding for C3 firmware clocks.
