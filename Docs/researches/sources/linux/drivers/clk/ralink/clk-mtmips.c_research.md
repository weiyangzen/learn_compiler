# Research: sources/linux/drivers/clk/ralink/clk-mtmips.c

## Purpose
This file is the shared clock and reset provider for multiple MTMIPS SoCs, including RT2880, RT305x, RT3352, RT3883, RT5350, MT7620, MT7628, and MT7688. It centralizes per-SoC clock tables and rate formulas behind one implementation.

## Important APIs/Data Structures
- `struct mtmips_clk_data` selects the per-SoC base, fixed, factor, and peripheral clock tables.
- `struct mtmips_clk_priv` carries the syscon regmap and active SoC data.
- Multiple `*_recalc_rate()` helpers decode CPU, PLL, bus, peripheral, and xtal rates from syscon registers.
- `mtmips_of_match[]` binds compatible strings to the right table set.
- `struct mtmips_rst` plus `reset_control_ops` export 32 reset lines.

## Control Flow
Early OF init uses `CLK_OF_DECLARE_DRIVER()` for each supported compatible. `mtmips_clk_init()` maps syscon, applies the MT7620 USB clock-divider quirk when needed, selects the SoC-specific table set, registers base/fixed/factor/peripheral clocks, and publishes an OF provider. A later platform driver probe only initializes the reset controller for the same compatible set.

## Dependencies
The driver depends on syscon/regmap, common clock framework helpers, reset-controller APIs, and compatible-string selection from DT.

## Integration Points
Every supported SoC compatible routes through `mtmips_of_match[]`. Peripheral clocks are named after device MMIO addresses, so existing device nodes can bind by clock-name without extra per-device glue.

## Risks
This file is dense with SoC-specific tables and bitfield decoders, so an error in one table can affect only one family and go unnoticed elsewhere. The reset driver and early clock provider also share the same compatible matrix, which must stay aligned.

## Test/Build Signals
Static coverage comes from compiling across many SoC configs or `COMPILE_TEST`. Runtime signals are accurate reported rates on each family, successful provider registration during early boot, and working reset operations from the platform driver.
