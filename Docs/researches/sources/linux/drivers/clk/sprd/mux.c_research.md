# Research: sources/linux/drivers/clk/sprd/mux.c

## Purpose
This file implements parent-selection logic for Spreadtrum mux clocks. It supports both straightforward parent index encoding and irregular hardware encodings translated through per-clock tables.

## Important APIs/Data Structures
The important type is `struct sprd_mux_ssel` from `mux.h`, which describes shift, width, and optional translation table. The exported helpers are `sprd_mux_helper_get_parent()` and `sprd_mux_helper_set_parent()`. `sprd_mux_ops` exposes `.get_parent`, `.set_parent`, and `.determine_rate = __clk_mux_determine_rate`.

## Control Flow
`sprd_mux_helper_get_parent()` reads the mux field, extracts the raw selector, and either returns it directly or translates it through `mux->table` into a logical parent index. `sprd_mux_helper_set_parent()` performs the inverse operation, optionally mapping the logical index through the table before rewriting the bitfield. The standalone `clk_ops` wrappers simply recover `struct sprd_mux` and call the helpers.

## Dependencies
This file depends on regmap, common clock mux rate-determination logic, and a valid parent list already attached to the `clk_hw`. When translation tables are used, correctness also depends on `clk_hw_get_num_parents()` matching the table semantics.

## Integration Points
Standalone mux clocks and composite clocks both call these helpers. In the SoC files they are used for root source selection, bus source selection, debug clock selection, and many peripheral parents, especially in SC9863A where `clk_parent_data` drives richer parent descriptions.

## Risks
The table-based reverse mapping in `sprd_mux_helper_get_parent()` assumes table entries are monotonic ranges and returns the last parent if no earlier range matches. That is compact but subtle; a malformed table can silently map selectors to the wrong parent. Like other helpers, regmap access errors are ignored.

## Test/Build Signals
Build success is straightforward because the file exports the helpers and `sprd_mux_ops`. Runtime signals are accurate `clk_get_parent()` results, successful parent switching, and correct rate propagation through muxes that feed composite or gate clocks.
