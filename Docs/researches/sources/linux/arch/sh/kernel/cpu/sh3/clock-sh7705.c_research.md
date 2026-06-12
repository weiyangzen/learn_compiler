# Research: sources/linux/arch/sh/kernel/cpu/sh3/clock-sh7705.c

## Purpose
This file specializes SH-3 clock decoding for SH7705, using the same divisor tables as generic SH-3 but a different `FRQCR` bit layout.

## Important APIs/data structures
- `stc_multipliers`, `ifc_divisors`, `pfc_divisors`: reused ratio tables.
- `master_clk_init()`: multiplies the root clock using the low two `FRQCR` bits.
- `module_clk_recalc()`, `bus_clk_recalc()`, `cpu_clk_recalc()`: decode SH7705-specific `FRQCR` fields to compute derived rates.
- `sh7705_clk_ops[]`: operation table exported through `arch_init_clk_ops()`.

## Control flow
- The callbacks read `FRQCR` and use simpler SH7705-specific bit slices than the generic SH-3 version.
- `master_clk_init()` updates the base rate once during clock initialization.
- Recalc callbacks divide the parent rate for module, bus, and CPU clocks whenever queried.
- `arch_init_clk_ops()` exposes these callbacks by index to the common SH clock code.

## Dependencies
- SH clock framework headers and `FRQCR` register definitions.
- SH7705 hardware behavior matching the hard-coded bitfield extraction.
- Callers that share the same op-index convention as other SH clock backends.

## Integration points
- Selected by the SH-3 makefile for `CONFIG_CPU_SUBTYPE_SH7705`.
- Downstream clock consumers inherit SH7705 timing through these recalc callbacks.
- Serial, timer, and interrupt timing behavior depends on these formulas being correct.

## Risks
- The file differs from generic SH-3 primarily in bitfield placement, making accidental reuse of the wrong parser easy.
- Derived clock errors can look like peripheral bugs rather than clock bugs.
- No fallback exists for unexpected `FRQCR` encodings.

## Test/build signals
- Build signal is successful selection and linkage for SH7705 kernels.
- Runtime checks should confirm expected serial baud rates and timer frequencies.
- Regressions would likely appear as system-wide timing errors on SH7705 only.

