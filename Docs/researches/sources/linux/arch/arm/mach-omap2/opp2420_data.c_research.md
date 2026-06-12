# Research: sources/linux/arch/arm/mach-omap2/opp2420_data.c

## Purpose
Stores the legacy OMAP2420 PRCM configuration table that predates the newer generic OPP framework. The table captures validated clock ratio sets, DPLL settings, and SDRC timing bases for supported crystal rates.

## Important APIs/Data Structures
- `const struct prcm_config omap2420_rate_table[]` is the only exported artifact.
- Each row encodes crystal speed, DPLL speed, MPU speed, multiple clock-divider register values, SDRC refresh defaults, and applicability flags.

## Control Flow
- No executable logic; consumers scan the array until the all-zero sentinel entry.
- Rows are ordered fastest to slowest, including bypass boot configurations.

## Dependencies
- Uses `struct prcm_config` and bitfield macros from `opp2xxx.h`.
- Uses SDRC timing constants from `sdrc.h` and related clock definitions from `clock.h`.

## Integration Points
- Acts as a data source for old OMAP2 clock/PRCM code rather than the modern PM OPP core.
- Coupled to SDRC refresh timing, so it influences both CPU speed selection and memory-controller programming.

## Risks
- The file explicitly notes missing voltage data and incomplete crystal-rate coverage, so dynamic scaling support is inherently partial.
- Because the format is deprecated, maintenance risk is high: future refactors may overlook these legacy consumers.

## Test/Build Signals
- Build signal is successful compilation of OMAP2 clock/PRCM code.
- Runtime signal is correct selection of supported PRCM sets on OMAP2420 hardware, especially stable boot and memory timings.
