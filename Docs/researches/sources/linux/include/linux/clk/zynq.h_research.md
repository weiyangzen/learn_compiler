# Research: sources/linux/include/linux/clk/zynq.h

## Purpose
This header declares Zynq clock initialization and PLL registration helpers.

## Important APIs/Data Structures
Public APIs are `zynq_clock_init()` and `clk_register_zynq_pll(const char *name, const char *parent, void __iomem *pll_ctrl)`. The PLL helper returns a `struct clk *`.

## Control Flow
Platform initialization calls `zynq_clock_init()` to set up the SoC clock tree. Clock provider code can register a Zynq PLL by naming it, selecting its parent, and passing the mapped PLL control register.

## Dependencies
It depends on `struct clk`, `void __iomem`, and the common clock framework implementation that backs the returned clock handle.

## Integration Points
The header connects Zynq platform bring-up and PLL provider registration to the generic clock framework.

## Risks
The PLL control pointer must refer to the correct mapped register. Misnamed parents or invalid register bases can produce failed registration or incorrect rates.

## Test/Build Signals
Build signal is successful symbol resolution for Zynq clock code. Runtime signals include registered PLL clocks, correct parent linkage, and expected rates after initialization.
