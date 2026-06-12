# Research: sources/linux/drivers/clk/tegra/cvb.c

## Purpose
This file converts NVIDIA Tegra CVB tables into Linux OPP entries. It turns speedo/process-specific polynomial voltage tables into `(frequency, voltage)` operating points for DVFS consumers such as CPU or GPU drivers.

## Important APIs/Data Structures
- Exported APIs: `tegra_cvb_add_opp_table()` and `tegra_cvb_remove_opp_table()`.
- Internal helpers:
  - `get_cvb_voltage()` evaluates the quadratic CVB polynomial.
  - `round_cvb_voltage()` applies voltage scaling and regulator-step alignment.
  - `round_voltage()` rounds min/max rail constraints up or down.
  - `build_opp_table()` iterates table entries and calls `dev_pm_opp_add()`.
- Consumes `struct cvb_table`, `struct cvb_table_freq_entry`, `struct cvb_coefficients`, and `struct rail_alignment` from `cvb.h`.

## Control Flow
`tegra_cvb_add_opp_table()` scans the supplied table array and selects the first entry whose `speedo_id` and `process_id` match, allowing `-1` as a wildcard. It then calls `build_opp_table()`, which:
1. Rounds the table min/max millivolt limits against the regulator alignment.
2. Walks `entries[]` until it sees `freq == 0` or a frequency above `max_freq`.
3. Computes a DFLL voltage from the speedo polynomial.
4. Applies voltage scaling, alignment, and min/max clamping.
5. Adds each OPP with `dev_pm_opp_add()`.

`tegra_cvb_remove_opp_table()` mirrors the same frequency walk and removes OPPs via `dev_pm_opp_remove()`.

## Dependencies
- Linux OPP framework from `linux/pm_opp.h`.
- Common math/macros from `linux/kernel.h`.
- Error-pointer helpers from `linux/err.h`.
- Device-specific CVB data supplied by Tegra clock or DVFS drivers.

## Integration Points
- Used by Tegra platform code that knows the SoC speedo value, process ID, and regulator alignment.
- Publishes results into the generic OPP layer rather than programming clocks directly.
- The returned `const struct cvb_table *` lets the caller retain the matched table for later removal.

## Risks
- `build_opp_table()` does not roll back OPPs already added if a later `dev_pm_opp_add()` fails, so callers can observe partially populated tables after an error.
- Matching stops at the first compatible table, so table ordering is semantically important.
- Voltage rounding mixes millivolt and microvolt arithmetic; a wrong `voltage_scale` or alignment step can silently over- or under-voltage a rail.

## Test/Build Signals
- No direct tests are present; the main runtime signal is whether OPP registration succeeds and consumers can set rates without OPP lookup failures.
- Build-time confidence is limited to type checking against the OPP API and CVB header.
- Because the logic is table driven, regressions often surface only on hardware with specific speedo/process combinations.
