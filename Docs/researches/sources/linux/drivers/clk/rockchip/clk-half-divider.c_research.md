# Research: sources/linux/drivers/clk/rockchip/clk-half-divider.c

## Purpose

This file implements a Rockchip-specific divider whose hardware divisor formula is `(2 * value + 3) / 2` rather than a plain integer divider. It also exposes a composite registration helper that can combine this divider with optional mux and gate stages.

## Important APIs/Data Structures

- `_is_best_half_div()` decides whether a candidate output rate is a better approximation than the current best according to either closest or floor-style rounding.
- `clk_half_divider_recalc_rate()`, `clk_half_divider_determine_rate()`, and `clk_half_divider_set_rate()` are the custom divider operations implementing the half-divider formula.
- `clk_half_divider_bestdiv()` searches either the local divider space or the parent-rate space, depending on whether `CLK_SET_RATE_PARENT` is allowed.
- `rockchip_clk_register_halfdiv()` is the public constructor. It optionally instantiates a mux, a standard gate, and this custom divider, then registers them as one composite clock.

## Control Flow

- For pure recalc, the driver reads the raw register field, converts it to the effective divisor via `val * 2 + 3`, and returns `parent_rate * 2 / divisor`.
- For determine-rate, the driver either computes the best local divider directly or iterates candidate divider values while asking the parent clock to round to compatible rates.
- For set-rate, it derives the register value from the requested output rate and parent rate, then updates the divider bits using either hiword-mask semantics or a read-modify-write sequence under the optional lock.
- Registration allocates only the subblocks requested by the caller: mux if `num_parents > 1`, gate if `gate_offset >= 0`, and divider if `div_width > 0`.

## Dependencies

- Common clock framework composite helpers plus standard mux, gate, and divider support structs.
- Raw MMIO register access and optional spinlock protection.
- Rockchip-local shared definitions from `clk.h`.

## Integration Points

- SoC-specific Rockchip drivers use `rockchip_clk_register_halfdiv()` for branches whose divider field follows the half-divider encoding instead of the standard CCF divider formula.
- Because the helper returns a composite clock, it integrates cleanly with the same parent/gate registration patterns used by other Rockchip branch clocks.
- Parent-rate negotiation depends on the surrounding clock tree honoring `CLK_SET_RATE_PARENT` when the caller enables that behavior.

## Risks

- The nonstandard divider formula means generic divider helpers would be wrong for this hardware; callers must select this helper deliberately.
- The best-divider search can ask the parent clock to round many candidate rates. That is correct but can amplify the effects of an inaccurate or expensive parent round-rate implementation.
- When no suitable candidate is found, the code falls back to the maximum divider and rounds the parent toward 1 Hz, which is safe but can produce large rate error.

## Test/Build Signals

- Build signal: this file is part of the common Rockchip helper set and depends on CCF composite-clock support.
- Functional signal: readback through `recalc_rate()` should match the half-divider formula encoded in the register field.
- Parent-rate signal: on clocks with `CLK_SET_RATE_PARENT`, `determine_rate()` should update both `req->rate` and `req->best_parent_rate` consistently with the searched divider.
- Integration signal: composite registration should work for divider-only, mux+divider, gate+divider, or mux+gate+divider branches depending on the caller’s offsets and widths.
