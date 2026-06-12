# Research: sources/linux/drivers/clk/zynq/Makefile

## Purpose
This Makefile builds the Zynq clock controller implementation and its PLL support for the PS7 clock tree.

## Important APIs/Data Structures
- `obj-y += clkc.o pll.o` includes the top-level clock-controller setup file and the separate Zynq PLL helper.

## Control Flow
- Both objects are always linked when the Zynq clock directory is entered.

## Dependencies
- Depends on parent Kbuild logic for Zynq platform support.

## Integration Points
- `clkc.o` consumes the PLL helper routines implemented in `pll.o`.

## Risks
- No per-object config granularity exists here; the parent platform config must ensure the directory is entered only when appropriate.

## Test/Build Signals
- Build success is the only signal in this file.
