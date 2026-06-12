# Research: sources/linux/drivers/clk/ti/dpll44xx.c

## Purpose
This file adds OMAP4-specific DPLL behaviors that are not covered by the generic OMAP3 DPLL implementation, mainly gate-control handling for DPLL outputs and rate determination/recalculation when the REGM4XEN x4 multiplier is involved.

## Important APIs/data structures
- `omap4_dpllmx_allow_gatectrl()` / `omap4_dpllmx_deny_gatectrl()`: manipulate output gate-control bits in `clksel_reg`.
- `clkhwops_omap4_dpllmx`: exported `clk_hw_omap_ops` for DPLL x2 / m4xen outputs.
- `omap4_dpll_lpmode_recalc()`: computes whether low-power mode can be enabled based on rounded M/N values.
- `omap4_dpll_regm4xen_recalc()`: current-rate calculation that multiplies by 4 when REGM4XEN is set.
- `omap4_dpll_regm4xen_determine_rate()`: rate selection path that optionally retries with target rate divided by 4 to leverage REGM4XEN.

## Control flow
Rate determination first checks whether the requested rate matches the bypass parent and can use bypass mode. Otherwise it tries standard DPLL rounding. If that fails, it retries with `rate / 4`; on success it marks `last_rounded_m4xen = 1` and scales `last_rounded_rate` back up. It then recomputes low-power-mode eligibility.

Recalc reads the generic DPLL rate and conditionally multiplies it by four if the control register exposes `REGM4XEN`. The gatectrl allow/deny ops simply toggle output gating policy in the `clksel_reg`.

## Dependencies
- Generic DPLL rounding from `omap2_dpll_determine_rate()` in `clkt_dpll.c`.
- Shared DPLL object state from `struct dpll_data`.
- Register access via `ti_clk_ll_ops`.
- `dpll.c` for hookup into DPLL `clk_ops`.

## Integration points
- `dpll.c` uses these functions for OMAP4/OMAP5/DRA7 DPLL m4xen and x2 registrations.
- The runtime programmer in `dpll3xxx.c` consumes `last_rounded_m4xen` and `last_rounded_lpmode` set here.

## Risks
- The determine-rate path mutates cached state in `dpll_data`, so callers must preserve sequencing with later set-rate.
- Gate-control helpers assume `clksel_reg` is valid; `dpll.c` explicitly drops hw ops when a register is missing.

## Test/build signals
- Build signal: file is small but critical for OMAP4-family DPLL registrations.
- Runtime signal: rates only reachable through REGM4XEN should succeed on the second determine-rate attempt.
- Runtime signal: low-power mode decisions depend on the `fint`/`fout` thresholds encoded here.
