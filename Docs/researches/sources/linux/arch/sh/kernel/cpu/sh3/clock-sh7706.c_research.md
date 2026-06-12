# Research: sources/linux/arch/sh/kernel/cpu/sh3/clock-sh7706.c

## Purpose
This file provides SH7706-specific SH-3 clock decoding, including custom multiplier/divisor tables that differ from both generic SH-3 and SH7705.

## Important APIs/data structures
- `stc_multipliers`, `ifc_divisors`, `pfc_divisors`: SH7706-specific ratio tables.
- `master_clk_init()`: updates the root clock using the SH7706 peripheral-clock encoding.
- `module_clk_recalc()`, `bus_clk_recalc()`, `cpu_clk_recalc()`: decode `FRQCR` and compute derived rates.
- `sh7706_clk_ops[]`: callback table returned by `arch_init_clk_ops()`.

## Control flow
- All callbacks read `FRQCR`, derive an index from fixed bitfields, and then apply the SH7706-specific lookup tables.
- The module and CPU clocks divide the parent rate; bus clock also divides according to `stc_multipliers`.
- `arch_init_clk_ops()` publishes the four callback tables to common clock code.

## Dependencies
- SH raw I/O, clock framework structures, and `FRQCR` definitions.
- Accurate SH7706 silicon-specific encoding assumptions.

## Integration points
- Enabled only for SH7706 in the SH-3 backend makefile.
- All frequency-sensitive drivers on SH7706 inherit their logical rates from these formulas.
- Works alongside SH7706 platform setup and probe code, but only handles clock math.

## Risks
- The custom tables are compact and non-obvious, so accidental edits are hard to review.
- Any mismatch between hardware and table encoding impacts all derived clocks.
- The lack of runtime sanity checks makes hardware validation important.

## Test/build signals
- Build signal is successful subtype-specific linkage.
- Runtime signal is that SH7706 peripherals run at expected rates.
- Serial/timer misbehavior after a clock change would be a strong regression indicator.

