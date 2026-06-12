# Research: sources/linux/drivers/clk/imx/clk-fracn-gppll.c

## Purpose
Implements the newer fractional-N GPPLL and integer GPPLL variants used by recent i.MX SoCs, using predefined rate tables plus direct register programming for power, bypass, and lock sequencing.

## Important APIs/Data Structures
`struct clk_fracn_gppll` stores base address, rate table pointer/count, and flags. Two exported global descriptors, `imx_fracn_gppll` and `imx_fracn_gppll_integer`, package the default rate tables, and constructors `imx_clk_fracn_gppll()` / `imx_clk_fracn_gppll_integer()` build clock instances.

## Control Flow
`determine_rate` chooses the nearest supported table entry not exceeding the request, `recalc_rate` tries to match live register fields back to a table entry before falling back to formula-based computation, and `set_rate` disables hardware control, output, and power, writes numerator/denominator/divider fields from the selected table entry, powers the PLL back up, enables output, and waits for lock. Prepare/unprepare toggle bypass/output/power bits while `is_prepared` inspects power and lock state.

## Dependencies
Depends on iopoll helpers, bitfield macros, `asm/div64.h`, shared i.MX clock declarations, and a rate-table type declared in the shared header.

## Integration Points
Used by newer i.MX clock trees that want a curated set of validated GPPLL rates instead of arbitrary fractional programming. The exported global descriptors let SoC code share common tables.

## Risks
`set_rate` assumes the requested rate exists in the table; passing an unsupported rate would produce a null table pointer path unless callers always pre-round via `determine_rate`. Because the tables are authoritative, silicon revisions needing additional rates must update both software tables and any consumer assumptions.

## Test/Build Signals
Build signals are the exported table descriptors and constructor symbols. Runtime signals include successful lock polling, correct output frequencies, and stable matching between recalculated live settings and table rates.
