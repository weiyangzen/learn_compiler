# Research: sources/linux/arch/sh/kernel/cpu/sh3/clock-sh3.c

## Purpose
This file implements the generic SH-3 clock-framework callbacks that derive master, module, bus, and CPU clocks by decoding `FRQCR` bitfields.

## Important APIs/data structures
- `stc_multipliers`, `ifc_divisors`, `pfc_divisors`: lookup tables that translate `FRQCR` encodings into clock ratios.
- `master_clk_init()`: scales the root clock rate using the peripheral-clock divisor encoding.
- `module_clk_recalc()`, `bus_clk_recalc()`, `cpu_clk_recalc()`: recompute child clock rates from the parent rate and the decoded ratios.
- `sh3_clk_ops[]`: ordered table returned through `arch_init_clk_ops()`.

## Control flow
- Each callback reads `FRQCR` with `__raw_readw()` and extracts subtype-specific bitfields into an index.
- `master_clk_init()` adjusts the incoming root clock once at initialization time.
- Recalc callbacks divide the parent rate for module, bus, and CPU clocks when the clock framework queries them.
- `arch_init_clk_ops()` hands back one of the four operation tables based on an integer selector from higher-level SH clock code.

## Dependencies
- SH clock framework types from `<asm/clock.h>`.
- Register definitions from `<asm/freq.h>` and raw I/O helpers from `<asm/io.h>`.
- A caller that knows the `idx` ordering expected by `sh3_clk_ops[]`.

## Integration points
- Generic SH clock registration code calls `arch_init_clk_ops()` to attach these operations to specific logical clocks.
- Any driver depending on module, bus, or CPU clock rates ultimately uses the formulas defined here.
- Board code can alter the root clock before these callbacks run, but this file owns the `FRQCR` decoding for generic SH-3.

## Risks
- The meaning of `idx` is implicit, so reordering `sh3_clk_ops[]` would break callers.
- `FRQCR` decoding is hardware-specific and opaque; a bad bitfield interpretation can skew all derived clocks.
- No validation exists for out-of-range encodings beyond lookup-table sizing.

## Test/build signals
- Build signal is type-correct integration with the SH clock framework.
- Runtime validation is correct derived clock frequencies on generic SH-3 hardware.
- Clock drift would manifest indirectly through broken serial baud rates, timer frequencies, or peripheral timing.

