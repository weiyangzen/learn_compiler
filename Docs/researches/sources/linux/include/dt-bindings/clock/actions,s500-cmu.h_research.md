# Research: sources/linux/include/dt-bindings/clock/actions,s500-cmu.h

## Purpose
Defines device-tree clock ID constants for the Actions Semi S500 CMU clock controller.

## Important APIs/Data Structures
IDs cover no-clock, fixed LOSC/HOSC clocks, core/device/DDR/NAND/display/ethernet/audio PLLs, system clocks, peripheral clocks, and `CLK_NR_CLKS`.

## Control Flow
DTS clock specifiers use these IDs; the S500 CMU provider maps each integer to a registered clock.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates Actions Semi S500 CMU DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
Clock IDs are binding ABI and `CLK_NR_CLKS` must remain one past the highest ID. Renumbering breaks existing S500 device trees.

## Test/Build Signals
Build signals are DTS preprocessing and provider table size consistency; runtime signals include devices acquiring expected S500 clocks.
