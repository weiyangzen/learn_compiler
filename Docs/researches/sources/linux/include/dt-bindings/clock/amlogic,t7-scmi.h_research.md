# Research: sources/linux/include/dt-bindings/clock/amlogic,t7-scmi.h

## Purpose
Defines device-tree clock ID constants for the Amlogic T7 SCMI clock controller clock controller.

## Important APIs/Data Structures
IDs cover firmware-exposed oscillator and PLL-derived clocks for DDR, audio, top, TCON, USB, MCLK, PCIe, Ethernet, EARC, SYS1, HDMI, SYS/AXI, fixed PLL/FCLK dividers, CPU, A73, and div16 outputs.

## Control Flow
DTS SCMI clock consumers pass these constants to the firmware SCMI clock provider, which performs the real rate/enable operations.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates Amlogic T7 SCMI clock controller DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
The IDs must match firmware SCMI clock numbering. Divergence between firmware and binding will cause clock lookup or rate-control failures.

## Test/Build Signals
Build signals are DTS preprocessing; runtime signals include successful SCMI clock operations for T7 system, CPU, and PLL-derived clocks.
