# Research: sources/linux/arch/arm/mach-omap1/opp_data.c

## Purpose
Static OMAP1 MPU operating-point table. It maps target CPU frequencies and crystal inputs to DPLL and CKCTL programming values and tags each row with the SoC families that can use it.

## Important APIs/Data Structures
- `omap1_rate_table[]`: ordered `struct mpu_rate` array terminated by a zero row.
- Per-entry fields encode MPU rate, input crystal rate, PLL output, CKCTL value, DPLL control value, and family flags such as `CK_16XX` or `CK_1710`.

## Control Flow
- No executable flow; the table is searched by the clock code during rate selection and rounding.

## Dependencies
- Depends on flag definitions from `clock.h` and the data shape from `opp.h`.

## Integration Points
- Used by `clock.c` table-based helpers to translate abstract clock requests into concrete register values.

## Risks
- Table correctness is critical; an incorrect CKCTL/DPLL pair would produce unstable clocks.
- Because multiple SoC families share some entries, the `flags` field must stay aligned with actual hardware support.

## Test/Build Signals
- Build signal is successful linkage of the global `omap1_rate_table`.
- Runtime signals are stable CPU-frequency selections and correct rate rounding for supported crystal/SoC combinations.
