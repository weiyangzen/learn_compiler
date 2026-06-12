# Research: sources/linux/drivers/clk/spear/clk.c

## Purpose
This file provides a single shared helper for SPEAr clock implementations: a table-index-based rate rounding routine. It centralizes the "walk a monotonic rate table and pick the nearest lower/previous entry" policy used by multiple synthesizer helpers.

## Important APIs/Data Structures
The sole public API is `clk_round_rate_index()`. It accepts a `clk_calc_rate` callback, a requested rate, the parent rate, the number of rate-table entries, and an output index pointer.

## Control Flow
The helper iterates rate-table indices in order, recomputes the candidate rate through the callback, and stops once the requested rate falls below the current candidate. If that happens after at least one successful step, it returns the previous rate and decrements the index; if the loop reaches the end, it clamps to the last table entry.

## Dependencies
The file depends only on Linux clock-provider types, basic integer types, and the callback/structure declarations from `clk.h`.

## Integration Points
`clk-aux-synth.c`, `clk-frac-synth.c`, `clk-gpt-synth.c`, and the VCO side of `clk-vco-pll.c` all use this helper to interpret their rate tables consistently. The helper therefore defines the monotonic-ordering contract that those table declarations must follow.

## Risks
The algorithm assumes the supplied callback generates rates ordered compatibly with table index order; if a table is not monotonic, the chosen index can be wrong even though the code appears to work. It also prefers the immediately previous entry once the request undershoots the current candidate, so its behavior is "table-ordered nearest" rather than an exhaustive global best match.

## Test/Build Signals
This file has no standalone runtime registration; its signals are indirect through all synthesizer helpers that call it. Good signs are correct rounded-rate selection across the helper clocks and no off-by-one index behavior when requests sit between adjacent table entries.
