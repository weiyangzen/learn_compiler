# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7763.c

## Purpose
Describes the SH7763 clock tree hooks used by the legacy SuperH clock framework. The file derives master, module, bus, CPU, and SHyway clock rates from `FRQCR`, then publishes the extra `shyway_clk` lookup needed by on-chip consumers.

## Important APIs/Data Structures
- `bfc_divisors`, `p0fc_divisors`, and `cfc_divisors` encode the hardware divider tables read from `FRQCR`.
- `master_clk_init()`, `module_clk_recalc()`, `bus_clk_recalc()`, and `shyway_clk_recalc()` are the SoC-specific rate callbacks behind `struct sh_clk_ops`.
- `sh7763_clk_ops[]` is the dispatch table returned by `arch_init_clk_ops()` to the generic clock core.
- `sh7763_shyway_clk`, `sh7763_onchip_clocks[]`, and `lookups[]` add one SH7763-specific derived clock and expose it through `clkdev`.

## Control Flow
Boot-time clock setup comes in two phases. `arch_init_clk_ops()` hands the generic SH clock layer the correct operation table for each top-level clock role. Later, `arch_clk_init()` calls `cpg_clk_init()`, fetches the already-registered `master_clk`, assigns it as the parent of `sh7763_shyway_clk`, registers that extra clock, and finally publishes a `clkdev` alias named `shyway_clk`.

## Dependencies
Depends on the SH legacy clock framework from `<asm/clock.h>` and register definitions from `<asm/freq.h>` / `<asm/io.h>`. Raw register access goes through `__raw_readl(FRQCR)`, so the divisor math is tied directly to SH7763 clock-generation hardware layout.

## Integration Points
Integrates with `cpg_clk_init()`, `clk_register()`, `clk_get()/clk_put()`, and `clkdev_add_table()`. Downstream platform code can resolve the extra bus fabric clock through the exported `CLKDEV_CON_ID("shyway_clk", ...)` mapping.

## Risks
The divisor tables assume the `FRQCR` bitfields only produce supported encodings; unsupported or undocumented values silently map to the placeholder divisors in the static arrays. Because rates are recomputed from raw register reads, any board-specific mismatch in parent clock programming propagates directly into all derived clocks.

## Test/Build Signals
Build signal is successful linkage into the SH4A clock framework with `arch_init_clk_ops()` and `arch_clk_init()` defined. Runtime validation is mostly indirect: clocks must register cleanly, and drivers that request `shyway_clk` must observe plausible frequencies.
