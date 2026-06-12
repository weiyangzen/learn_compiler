# Research: sources/linux/drivers/clk/clk-multiplier.c

## Purpose
Provides the generic common clock framework helper for multiplier clocks. It implements readback, best-rate selection, and register programming for clocks whose output is `parent_rate * multiplier`.

## Important APIs/data structures
- `struct clk_multiplier`: framework data consumed through `to_clk_multiplier(hw)`.
- `clk_multiplier_ops`: exported `clk_ops` with `.recalc_rate`, `.determine_rate`, and `.set_rate`.
- Helper routines:
  `__get_mult()`, `__bestmult()`, and `__is_best_rate()`.

## Control flow
- `clk_multiplier_recalc_rate()` reads the multiplier field, applies zero-bypass rules when configured, and returns `parent_rate * value`.
- `clk_multiplier_determine_rate()` computes the best multiplier and possibly best parent rate, depending on whether `CLK_SET_RATE_PARENT` is set on the clock.
- `__bestmult()` handles two cases:
  without parent-rate propagation it clamps the requested multiplier into the field range;
  with parent-rate propagation it iterates candidate multipliers, asks the parent to round its rate, and chooses the best resulting clock rate.
- `clk_multiplier_set_rate()` converts the requested output back into a multiplier, takes the optional lock, updates the register field, and writes it back.

## Dependencies
- Common clock framework.
- MMIO accessors with optional big-endian handling.
- Optional caller-supplied spinlock for shared registers.

## Integration points
- Exported `clk_multiplier_ops` is consumed by SoC-specific drivers that build `struct clk_multiplier` objects elsewhere.
- Works with parent-rate propagation through standard CCF `clk_hw_round_rate()` logic.

## Risks
- There is no registration helper here; callers must construct `struct clk_multiplier` correctly, including width/shift/flags.
- Search space in `__bestmult()` iterates all multipliers from `1` to `maxmult - 1`; large widths would increase cost.
- Zero-bypass semantics can be surprising if callers do not align hardware behavior with `CLK_MULTIPLIER_ZERO_BYPASS`.

## Test/build signals
- Exported GPL symbol only; no standalone tests in this file set.
- Confidence comes from narrow arithmetic logic and reuse of standard CCF rate negotiation.
