# Research: sources/linux/include/dt-bindings/clock/actions,s900-cmu.h

## Purpose
Defines device-tree clock ID constants for the Actions Semi S900 CMU clock controller.

## Important APIs/Data Structures
IDs cover fixed clocks, PLLs, CPU/NOC/AHB/APB/DMAC, display/media/GPU/I2C/I2S/NAND/PWM/SD/SPI/UART/USB/HDMI/eDP/DDR/ethernet clocks, and `CLK_NR_CLKS`.

## Control Flow
Device-tree clock specifiers carry these constants to the S900 CMU provider, which registers and returns the matching clocks.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates Actions Semi S900 CMU DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
Some IDs are intentionally sparse. Provider arrays and DTS references must preserve exact numeric values.

## Test/Build Signals
Build signals are successful DTS preprocessing; runtime signals include expected S900 display, media, USB, and bus clocks resolving by ID.
