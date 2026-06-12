# Research: sources/linux/drivers/clk/ti/apll.c

## Purpose
This file implements TI APLL clock support for two hardware families: DRA7 APLLs and older OMAP2 APLLs. It provides enable/disable logic, parent wiring, fixed-rate behavior for OMAP2, and DT registration hooks.

## Important APIs/Data Structures
- DRA7 path uses `dra7_apll_enable()`, `dra7_apll_disable()`, `dra7_apll_is_enabled()`, and `apll_ck_ops`.
- OMAP2 path uses `omap2_apll_enable()`, `omap2_apll_disable()`, `omap2_apll_is_enabled()`, `omap2_apll_recalc()`, and `omap2_apll_ops`.
- `omap_clk_register_apll()` is the common DT registration helper that resolves parents and registers the OMAP clock wrapper.
- OMAP2 autoidle support is exposed through `omap2_apll_hwops` with `allow_idle` and `deny_idle`.

## Control Flow
There are two independent DT entry points:
- `of_dra7_apll_setup()` allocates `dpll_data` and `clk_hw_omap`, resolves control and idlest registers, fills parent names, then hands registration to `omap_clk_register_apll()`.
- `of_omap2_apll_setup()` allocates the same wrapper types, reads `ti,clock-frequency` and `ti,idlest-shift`, resolves control/autoidle/idlest registers, and registers the clock directly.

Runtime behavior differs by family:
- DRA7 enables the APLL by writing `APLL_FORCE_LOCK`, then busy-waits for the idlest state to indicate lock.
- OMAP2 enables by writing the locked state, recalculates to a fixed configured rate only when enabled, and exposes autoidle state changes through the OMAP clock ops layer.

## Dependencies
- TI OMAP clock framework (`clock.h`, `struct clk_hw_omap`, `struct dpll_data`, `ti_clk_ll_ops`).
- OF helpers and TI DT naming/registration utilities.

## Integration Points
- Compatible strings:
  - `ti,dra7-apll-clock`
  - `ti,omap2-apll-clock`
- Integrates with the generic OMAP clock registration path and the TI low-level register access abstraction.
- OMAP2-specific autoidle hooks are consumed by `autoidle.c` through `clk_hw_omap_ops`.

## Risks
- `omap2_apll_set_autoidle()` reads `autoidle_reg` but writes back to `control_reg`, which is unusual and should be treated carefully when modifying this code.
- Both enable paths use large busy-wait loops; failures become boot-time delays and may still return only a generic busy error.
- Parent wiring is DT-order dependent; missing or delayed parents trigger retry logic in the DRA7 path.

## Test/Build Signals
- Build coverage comes from inclusion in multiple TI SoC builds through `clk-common`.
- Runtime signals are successful DT registration, provider creation, and lock transitions within the wait bounds.
- There are no direct tests; audio, peripheral, or power-domain failures often reveal APLL issues indirectly.
