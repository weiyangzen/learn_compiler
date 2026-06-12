# Research: sources/linux/arch/arm/mach-omap2/opp2430_data.c

## Purpose
Provides the legacy OMAP2430 PRCM configuration table, encoding valid ratio/DPLL combinations for that SoC’s older clock-management path.

## Important APIs/Data Structures
- `const struct prcm_config omap2430_rate_table[]` is the exported rate table.
- Entries capture crystal frequency, DPLL target, MPU speed, clock-divider register values, modem divider fields, SDRC refresh values, and SoC applicability flags.

## Control Flow
- Pure data file with a trailing all-zero sentinel.
- Ordered from faster to slower operating points plus bypass boot configurations.

## Dependencies
- Relies on `opp2xxx.h` macros, `sdrc.h`, and `clock.h`.
- Shares the deprecated `struct prcm_config` format with `opp2420_data.c`.

## Integration Points
- Consumed by legacy OMAP2430 PRCM/clock setup code rather than the generic OPP framework.
- Integrates CPU-speed and memory-refresh assumptions in one table, matching hardware validation sets.

## Risks
- Same legacy limitations as the 2420 table: no proper voltage data, incomplete rate coverage, and deprecated format.
- A single incorrect divider field can destabilize multiple domains because the table encodes whole-chip clock relationships.

## Test/Build Signals
- Build signal is successful compilation of OMAP2430 clock support.
- Runtime signal is stable bring-up and operation when the platform selects one of the encoded PRCM sets.
