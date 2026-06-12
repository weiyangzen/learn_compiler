# Research: sources/linux/arch/arm/mach-omap1/opp.h

## Purpose
Private OMAP1 operating-point header. It defines the MPU rate-table entry format used by the clock code to map target MPU rates to CKCTL and DPLL register values for specific SoC families.

## Important APIs/Data Structures
- `struct mpu_rate` with `rate`, `xtal`, `pll_rate`, `ckctl_val`, `dpllctl_val`, and SoC `flags`.
- Declaration of `omap1_rate_table[]`.

## Control Flow
- No runtime logic; this is a data contract consumed by clock code.

## Dependencies
- Includes `<linux/types.h>`.
- Shared by `clock.c` and `opp_data.c`.

## Integration Points
- Gives `omap1_select_table_rate()` and related helpers a normalized table format for frequency selection.

## Risks
- The structure directly mirrors hardware programming values, so wrong field semantics would misprogram clocks rather than simply misreport them.

## Test/Build Signals
- Build signal is successful compilation of the clock and OPP data files.
- Runtime validation is correct MPU-rate switching and rate rounding against the table contents.
