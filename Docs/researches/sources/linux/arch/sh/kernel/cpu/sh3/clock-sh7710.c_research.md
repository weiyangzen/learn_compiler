# Research: sources/linux/arch/sh/kernel/cpu/sh3/clock-sh7710.c

## Purpose
This file defines SH7710 clock-rate calculations using a single `md_table` for master, module, bus, and CPU clocks, each driven by different `FRQCR` bitfields.

## Important APIs/data structures
- `md_table`: shared multiplier/divisor table for all derived clocks.
- `master_clk_init()`: multiplies the root rate using the low three `FRQCR` bits.
- `module_clk_recalc()`, `bus_clk_recalc()`, `cpu_clk_recalc()`: divide the parent rate using other three-bit slices.
- `sh7710_clk_ops[]`: callback table exported through `arch_init_clk_ops()`.

## Control flow
- Each callback reads `FRQCR`, extracts a three-bit field, and indexes `md_table`.
- Initialization adjusts the incoming master clock once.
- Recalc callbacks divide the parent rate for module, bus, and CPU consumers.
- `arch_init_clk_ops()` returns a pointer from `sh7710_clk_ops[]` based on caller-supplied index.

## Dependencies
- SH clock framework headers and raw `FRQCR` access.
- Hardware documentation matching the field placement in this file.

## Integration points
- Selected for SH7710, and also reused for SH7720 by the SH-3 makefile.
- The same formulas therefore influence multiple SoC variants.
- Drivers relying on clock accuracy, especially serial and timer code, consume rates derived here.

## Risks
- Shared use across SH7710 and SH7720 means regressions can affect more than one subtype.
- The compact `md_table` hides the semantic meaning of each encoded ratio.
- Incorrect root-clock configuration upstream propagates through all derived rates.

## Test/build signals
- Build signal is successful subtype selection and linkage.
- Runtime validation should cover both SH7710 and any SH7720 configuration that reuses this backend.
- Clock-rate regressions show up as cross-subtype timing problems.

