# Research: sources/linux/drivers/clk/mxs/clk-pll.c

## Purpose
Implements the simple MXS PLL clock type: a fixed-rate output with explicit power and gate control bits.

## Important APIs/Data Structures
- `struct clk_pll` stores the base register, power-bit shift, and constant output rate.
- `clk_pll_prepare()` and `clk_pll_unprepare()` assert or clear the PLL power bit using the MXS SET/CLR register convention.
- `clk_pll_enable()` and `clk_pll_disable()` toggle the fixed gate bit at bit 31.
- `clk_pll_recalc_rate()` simply returns the configured constant rate.
- `mxs_clk_pll()` allocates and registers the clock instance.

## Control Flow
At registration time the caller provides the fixed output rate. Later prepare/enable operations map directly to MMIO writes, with a short `udelay(10)` after power-up before the clock is considered ready.

## Dependencies
Uses the MXS SET/CLR register layout from `clk.h`, direct MMIO access, and the common clock framework prepare/enable hooks.

## Integration Points
This primitive is used as the PLL root in both i.MX23 and i.MX28 clock trees and feeds the downstream reference, divider, and gate clocks built in the SoC-specific files.

## Risks
The implementation assumes a fixed-rate PLL and a universal gate bit at position 31; silicon variation would require a different driver. There is no lock polling beyond a fixed microsecond delay, so the file trusts hardware power-up timing completely.

## Test/Build Signals
Build coverage follows MXS clock builds. Runtime validation comes from successful enabling of downstream reference clocks and stable root rates matching the hard-coded PLL frequencies.
