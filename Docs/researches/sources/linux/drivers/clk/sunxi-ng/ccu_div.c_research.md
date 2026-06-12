# Research: sources/linux/drivers/clk/sunxi-ng/ccu_div.c

## Purpose
This file implements `clk_ops` for divider-style SUNXI CCU clocks, including optional gating, mux/predivider interaction, and fixed post-divider support.

## Important APIs/Data Structures
- `ccu_div_determine_rate_helper()` adapts the common divider algorithm to optional fixed post-dividers.
- `ccu_div_recalc_rate()` reads the divider field, applies mux predivision, calls `divider_recalc_rate()`, and optionally divides by `fixed_post_div`.
- `ccu_div_set_rate()` computes a divider value with `divider_get_val()` and writes it back under the shared spinlock.
- `ccu_div_ops` exports the full divider `clk_ops` set including parent selection through mux helpers.

## Control Flow
- Framework entry points call `ccu_div_ops`.
- Enable/disable/is_enabled are delegated to gate helpers.
- Parent operations are delegated to mux helpers.
- Rate determination goes through `ccu_mux_helper_determine_rate()`, which chooses the best parent then calls the divider-specific helper.
- Register writes optionally set `CCU_SUNXI_UPDATE_BIT` when the clock advertises `CCU_FEATURE_UPDATE_BIT`.

## Dependencies
- Linux divider helpers from the common clock framework.
- Local gate and divider headers.
- Indirect dependency on mux helper behavior through `ccu_mux_helper_*`.

## Integration Points
- Used by SoC-specific CCU descriptions for simple divisors and M-divider clocks.
- Cooperates with mux and gate helpers to model composite-style CCU register layouts.

## Risks
- Rate calculations depend on predivider handling being symmetric between recalc and set/determine paths.
- No explicit lock-wait is performed after writes; hardware that needs post-write settling must be modeled elsewhere.
- Update-bit handling is opt-in, so missing `CCU_FEATURE_UPDATE_BIT` in a clock description can leave hardware latched on stale settings.

## Test/Build Signals
- Build signal is successful export of `ccu_div_ops`.
- Runtime signals are correct divider rate reporting, parent switching, and stable writes on clocks that need the update bit.
