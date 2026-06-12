# Research: sources/linux/arch/sh/kernel/cpu/sh3/clock-sh7709.c

## Purpose
This file implements SH7709-specific clock decoding, notable for a bus-clock path that can multiply rather than divide the parent rate when a control bit is set.

## Important APIs/data structures
- `stc_multipliers`, `ifc_divisors`, `pfc_divisors`: SH7709 ratio lookup tables.
- `bus_clk_recalc()`: decodes an extra `FRQCR` bit and multiplies the parent rate by `stc_multipliers[idx]` when enabled.
- `master_clk_init()`, `module_clk_recalc()`, `cpu_clk_recalc()`: other ratio calculators.
- `sh7709_clk_ops[]`: op-table returned by `arch_init_clk_ops()`.

## Control flow
- Callbacks read `FRQCR` and extract the relevant field for each logical clock.
- `master_clk_init()` scales the root clock during initialization.
- `module_clk_recalc()` and `cpu_clk_recalc()` divide the parent clock.
- `bus_clk_recalc()` checks bit `0x0080`; when clear it uses a fixed index of 1, otherwise it composes an index and multiplies the parent rate.
- `arch_init_clk_ops()` returns the requested callback set by index.

## Dependencies
- SH clock framework, raw register I/O, and `FRQCR` definitions.
- Higher-level code that uses the same index ordering as other SH clock backends.

## Integration points
- Used by SH7709 kernels through the backend makefile.
- Affects bus timing seen by memory/peripheral subsystems more strongly than the simpler SH-3 backends because the bus path can multiply.
- Peripheral driver behavior indirectly depends on the rates computed here.

## Risks
- The bus-clock special case is easy to miss and makes this backend semantically different from neighboring files.
- A wrong multiply/divide interpretation can destabilize the whole SoC.
- There are no comments describing why index 1 is the fallback bus setting, so future maintenance relies on external hardware knowledge.

## Test/build signals
- Build signal is straightforward subtype-specific compilation.
- Runtime validation should include bus-sensitive peripherals in addition to serial/timer checks.
- Unexpected memory or peripheral timing issues on SH7709 can point back to this file.

