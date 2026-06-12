# Research: sources/linux/drivers/clk/ti/dpll3xxx.c

## Purpose
This file contains the active OMAP3/OMAP4-era DPLL control implementation: mode switching, lock/bypass/stop transitions, DPLL programming, spread-spectrum configuration, autoidle control, x2-output rate rules, and context save/restore.

## Important APIs/data structures
- Transition helpers: `_omap3_dpll_write_clken()`, `_omap3_wait_dpll_status()`, `_omap3_noncore_dpll_lock()`, `_omap3_noncore_dpll_bypass()`, `_omap3_noncore_dpll_stop()`.
- J-type helpers: `_lookup_dco()`, `_lookup_sddiv()`.
- SSC programming: `omap3_noncore_dpll_ssc_program()`.
- Main hardware programmer: `omap3_noncore_dpll_program()`.
- Public ops functions: `omap3_noncore_dpll_enable()`, `omap3_noncore_dpll_disable()`, `omap3_noncore_dpll_determine_rate()`, `omap3_noncore_dpll_set_parent()`, `omap3_noncore_dpll_set_rate()`, `omap3_noncore_dpll_set_rate_and_parent()`.
- Autoidle helpers: `omap3_dpll_autoidle_read()`, `omap3_dpll_allow_idle()`, `omap3_dpll_deny_idle()`, exported via `clkhwops_omap3_dpll`.
- Virtual output helpers: `omap3_find_clkoutx2_dpll()`, `omap3_clkoutx2_recalc()`.
- Context handling: `omap3_core_dpll_save_context()`, `omap3_core_dpll_restore_context()`, `omap3_noncore_dpll_save_context()`, `omap3_noncore_dpll_restore_context()`.

## Control flow
Enable/disable paths choose a DPLL operating mode based on current parent and target rate. Locked-mode rate changes require `omap3_noncore_dpll_set_rate()`, which depends on prior rounding results stored in `dpll_data` and then calls `omap3_noncore_dpll_program()`.

Programming forces bypass first, optionally updates FREQSEL, writes multiplier/divider and optional DCO/SDDIV fields, handles erratum i810 by disabling autoidle around register updates, applies M4XEN and low-power bits when present, optionally programs SSC, and finally re-locks the DPLL.

Autoidle helpers are separate because lock/bypass/stop transitions sometimes need to preserve or temporarily override low-power behavior. Save/restore logic captures raw mode and multiplier/divider state and can either replay the full programming sequence or simply restore mode bits.

## Dependencies
- Generic DPLL rate math and cached rounded values from `clkt_dpll.c`.
- `ti_clk_ll_ops` for register access and clockdomain control.
- Feature flags from `ti_clk_get_features()` for FREQSEL support, errata handling, and DPLL4 restrictions.

## Integration points
- `dpll.c` wires these functions into the appropriate `clk_ops` tables.
- SoC boot init code calling `clk_set_rate()` on DPLLs ultimately hits these routines.
- Clockdomain integration is optional but used when `clk->clkdm` is populated.

## Risks
- Set-rate requires `last_rounded_rate` to be precomputed; calling into it out of sequence returns `-EINVAL`.
- Errata and SoC-specific behaviors are feature-flag driven; wrong platform feature setup can corrupt DPLL programming.
- Some transitions busy-wait up to one million microseconds, so failures are expensive.

## Test/build signals
- Build signal: this file exports most TI DPLL runtime functions used by `dpll.c`.
- Runtime signal: failed transitions report `failed transition to 'locked'` or `'bypassed'`.
- Runtime signal: context save/restore correctness matters for suspend/resume and can be observed in resumed clock rates.
