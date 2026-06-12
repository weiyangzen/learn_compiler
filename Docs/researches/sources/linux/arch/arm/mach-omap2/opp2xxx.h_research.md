# Research: sources/linux/arch/arm/mach-omap2/opp2xxx.h

## Purpose
Defines the deprecated OMAP2xxx PRCM/OPP data format and the large macro set used to construct old-style PRCM ratio tables for OMAP2420 and OMAP2430.

## Important APIs/Data Structures
- `struct prcm_config` defines the legacy rate-table row format.
- The file exports extensive `#define` constants for clock-divider fields, DPLL multiplier/divider encodings, bypass modes, and SoC-specific ratio sets.

## Control Flow
- Header-only, no runtime flow.
- Macros are expanded into `prcm_config` table rows in `opp2420_data.c` and `opp2430_data.c`.

## Dependencies
- Self-contained for the most part; consumers combine it with SDRC and clock headers.

## Integration Points
- Directly used by the legacy OMAP2xxx rate tables.
- Indirectly affects PRCM register programming by encoding values that consumers copy into hardware configuration registers.

## Risks
- Macro-heavy register encodings are hard to audit and easy to misuse.
- Because this is deprecated compatibility infrastructure, errors may survive longer due to low test coverage and fewer active users.

## Test/Build Signals
- Build signal is successful preprocessing/compilation of legacy rate tables.
- Runtime confidence depends on correct behavior of consumers that load these encoded register values on OMAP2xxx hardware.
