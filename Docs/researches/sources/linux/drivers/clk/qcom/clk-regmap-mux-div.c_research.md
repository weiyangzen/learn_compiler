# Research: sources/linux/drivers/clk/qcom/clk-regmap-mux-div.c

## Purpose
- Implements a combined regmap-backed source mux and half-integer divider clock.
- Targets RCGR-style hardware that requires writing source and divider together followed by an update pulse.

## Important APIs/Data Structures
- `mux_div_set_src_div()` is the central low-level helper that writes `CFG_RCGR`, raises `CMD_RCGR_UPDATE`, and polls until the update clears.
- `mux_div_determine_rate()` searches across parents and divider values to find the closest achievable rate.
- `__mux_div_set_rate_and_parent()` computes the best `(src, div)` pair and programs it through `mux_div_set_src_div()`.
- Exported ops table `clk_regmap_mux_div_ops` supports parent changes, rate changes, combined parent/rate changes, determine-rate, and recalc-rate.

## Control Flow
- Determine-rate iterates over each parent and each legal divider, asking parents to round rates upward/downward until it finds the best match.
- Set-parent reuses the cached divider and only changes source.
- Set-rate reuses the cached source and computes the best divider, while combined set-rate-and-parent recomputes both.
- Recalc-rate reads current source and divider fields, maps the source through `parent_map`, and computes the effective rate as `parent * 2 / (div + 1)`.

## Dependencies
- Uses `clk-regmap-mux-div.h` and regmap I/O.
- Depends on generic CCF parent traversal and rate-rounding helpers.
- Uses delay and bit helper macros because update completion is polled in microseconds.

## Integration Points
- Useful for QCOM drivers where source selection and half-integer division share one RCGR-style register.
- The cached `src` and `div` fields in the descriptor let notifiers or surrounding drivers preserve context across partial operations.

## Risks
- The rate search is heuristic and stops early once it crosses the request; unusual parent behaviors could affect optimality.
- `mux_div_get_src_div()` logs an error if the config is marked dirty but otherwise leaves output pointers untouched, so callers implicitly trust stable hardware state.
- Correct `parent_map` ordering is essential for both parent reporting and set-rate choice.

## Test/Build Signals
- Exported `clk_regmap_mux_div_ops` and `mux_div_set_src_div()` show intended reuse.
- Runtime validation is successful update-bit clearing and correct combined parent/divider rate selection.
