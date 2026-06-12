# Research: sources/linux/arch/sh/kernel/cpu/sh4/clock-sh4.c

## Purpose
This file provides the generic non-SH4A SH-4 clock callbacks, deriving master, module, bus, and CPU clock rates from `FRQCR` fields.

## Important APIs/data structures
- `ifc_divisors` and `pfc_divisors`: lookup tables for IF and peripheral-clock ratios.
- `master_clk_init()`: scales the root clock by the peripheral factor extracted from `FRQCR`.
- `module_clk_recalc()`, `bus_clk_recalc()`, `cpu_clk_recalc()`: divide the parent rate for logical child clocks.
- `sh4_clk_ops[]`: callback table returned through `arch_init_clk_ops()`.

## Control flow
- `master_clk_init()` reads `FRQCR`, extracts low bits, and multiplies the base rate.
- Recalc callbacks each read `FRQCR`, decode a different field, and divide the parent clock accordingly.
- `arch_init_clk_ops()` returns the selected callback structure based on index.

## Dependencies
- SH clock framework, raw `FRQCR` definitions, and low-level I/O helpers.
- Higher-level clock registration code that understands the callback ordering.

## Integration points
- Built only for non-SH4A SH-4 systems via the makefile guard.
- Supplies rate math used by generic SH-4 clock consumers and platform setup.
- Peripheral timing across serial, timers, and buses depends on these formulas.

## Risks
- The file is a generic fallback, so variant-specific hardware quirks must not leak in unnoticed.
- A bad `FRQCR` parser affects the entire SoC clock tree.
- Lack of range checking means invalid encodings become silent timing bugs.

## Test/build signals
- Build signal is successful integration in non-SH4A kernels.
- Runtime validation includes expected serial and timer frequencies across supported SH-4 parts.
- Timing drift or unstable peripherals are likely symptoms of regressions here.

