# Research: sources/linux/arch/sh/kernel/cpu/sh3/clock-sh7712.c

## Purpose
This file implements SH7712 clock calculations with a simpler model: the master clock uses a small multiplier table while module and CPU clocks use a divisors table, and no dedicated bus-clock callback is provided.

## Important APIs/data structures
- `multipliers` and `divisors`: lookup tables for `FRQCR` encodings.
- `master_clk_init()`: scales the root clock from bits 8-9 of `FRQCR`.
- `module_clk_recalc()` and `cpu_clk_recalc()`: divide the parent clock using separate fields.
- `sh7712_clk_ops[]`: only three callback slots, reflecting the missing bus-clock handler.

## Control flow
- `master_clk_init()` reads `FRQCR`, derives a multiplier index from bits 8-9, and updates the root rate.
- Module and CPU recalc callbacks read other `FRQCR` slices and divide the parent rate.
- `arch_init_clk_ops()` returns one of the three operation tables when requested.

## Dependencies
- SH clock framework structures and raw `FRQCR` access.
- Callers must tolerate the shorter op table compared with other SH clock backends.

## Integration points
- Enabled for SH7712 in the backend makefile.
- Any common clock registration code querying indices beyond the provided three entries will not receive a handler.
- Timing-sensitive drivers on SH7712 depend on these tables.

## Risks
- The smaller callback set is easy to overlook when comparing against four-op SH-3 backends.
- The compressed divisor table encodes hardware assumptions without inline explanation.
- Errors here will primarily affect module and CPU frequencies, which can appear as broad system instability.

## Test/build signals
- Build signal is correct integration with common SH clock registration.
- Runtime checks should verify serial, timer, and CPU-rate assumptions specifically on SH7712.
- Missing or wrong bus-clock expectations in common code would be a structural integration bug to watch for.

