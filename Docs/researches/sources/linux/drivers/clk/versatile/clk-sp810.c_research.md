# Research: sources/linux/drivers/clk/versatile/clk-sp810.c

## Purpose
This file implements SP810 timer clock selection, exposing four timer clock muxes that choose between the SP810 `REFCLK` and `TIMCLK` parents.

## Important APIs/Data Structures
- `struct clk_sp810` owns the MMIO base, DT node, lock, and four `timerclken` child clocks.
- `struct clk_sp810_timerclken` stores channel number, `clk_hw`, registered `clk`, and back-pointer to the controller.
- `clk_sp810_timerclken_get_parent()` and `set_parent()` manipulate `SCCTRL_TIMERENnSEL`.
- `clk_sp810_timerclken_of_get()` resolves one-cell lookups to one of the four child clocks.

## Control Flow
- `clk_sp810_of_setup()` is called by `CLK_OF_DECLARE` for `arm,sp810`.
- It fills parent names from DT, maps the controller, and registers four mux clocks named `sp810_<instance>_<channel>`.
- If `assigned-clock-parents` is absent, it forces each channel to the 1 MHz parent before registration to preserve legacy behavior.
- It then adds a provider that takes one cell selecting timer channel 0-3.

## Dependencies
- Depends on AMBA SP810 register definitions, OF address helpers, MMIO access, and the common clock framework.

## Integration Points
- Early DT consumers can request one of the four timer clocks through the provider callback.
- The deprecated fallback path preserves old DTs that relied on a fixed 1 MHz default.

## Risks
- There is no teardown path because this is early-init registration.
- The forced default-parent behavior can hide DT issues and differs from modern explicit `assigned-clock-parents` semantics.
- Registration warnings are emitted with `WARN_ON()` but not handled programmatically.

## Test/Build Signals
- Build success requires `CONFIG_CLK_SP810`.
- Runtime signal is correct timer parent selection and stable clock lookup from DT consumers.
