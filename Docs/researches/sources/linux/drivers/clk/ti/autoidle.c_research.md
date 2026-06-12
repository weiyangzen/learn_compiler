# Research: sources/linux/drivers/clk/ti/autoidle.c

## Purpose
This file centralizes TI clock autoidle management. It tracks clocks that support hardware autoidle through DT metadata and exposes helper APIs to enable or disable autoidle globally or per OMAP clock.

## Important APIs/Data Structures
- `struct clk_ti_autoidle` stores register location, bit shift, invert flag, name, and list linkage for generic DT-described autoidle clocks.
- Public APIs:
  - `omap2_clk_deny_idle()`
  - `omap2_clk_allow_idle()`
  - `of_ti_clk_autoidle_setup()`
  - `omap2_clk_enable_autoidle_all()`
  - `omap2_clk_disable_autoidle_all()`
- Private helpers `_omap2_clk_deny_idle()` and `_omap2_clk_allow_idle()` drive `clk_hw_omap_ops` callbacks with refcounting.

## Control Flow
There are two layers:
1. Per-clock OMAP layer: `omap2_clk_deny_idle()` / `allow_idle()` convert `struct clk *` to `struct clk_hw_omap *`, then increment or decrement `autoidle_count` under `autoidle_spinlock`. The actual hardware callback fires only on transition to or from zero.
2. Generic DT layer: `of_ti_clk_autoidle_setup()` scans a node for `ti,autoidle-shift`, records the bit and optional inversion flag, and adds the entry to `autoidle_clks`. Global enable/disable helpers walk both the OMAP clock registry and this generic list.

## Dependencies
- TI OMAP clock core (`clock.h`, `omap2_clk_for_each()`, `omap2_clk_is_hw_omap()`).
- OF helpers for discovering autoidle properties.
- TI low-level clock register access through `ti_clk_ll_ops`.

## Integration Points
- Called by SoC clock init files such as `clk-2xxx.c`, `clk-33xx.c`, `clk-43xx.c`, `clk-44xx.c`, and `clk-54xx.c`, which usually disable autoidle during initialization.
- Consumes `allow_idle` / `deny_idle` hooks from specific clock implementations like the OMAP2 APLL path.
- Bridges legacy OMAP clock wrappers and newer DT-described raw autoidle bits.

## Risks
- The global list never prunes entries, which is fine for init-only usage but assumes static clock-controller lifetime.
- Incorrect `ti,invert-autoidle-bit` metadata flips the semantic meaning of enable/disable.
- The reference counting in `_omap2_clk_allow_idle()` assumes balanced callers; underflow is not guarded.

## Test/Build Signals
- Build confidence comes from widespread inclusion in TI OMAP2+ builds.
- Runtime signals are mostly power-management related: working idle transitions, no stuck clocks, and no regressions when enabling suspend.
- No explicit tests are present.
