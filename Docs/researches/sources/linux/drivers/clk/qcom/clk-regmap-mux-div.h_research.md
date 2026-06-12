# Research: sources/linux/drivers/clk/qcom/clk-regmap-mux-div.h

## Purpose
- Declares the descriptor and low-level helper for regmap-backed combined mux/divider clocks.

## Important APIs/Data Structures
- `struct clk_regmap_mux_div` stores RCGR register offset, source and divider field geometry, cached source/divider state, `parent_map`, embedded `clk_regmap`, and optional parent clock/notifier references.
- Declares `clk_regmap_mux_div_ops` and `mux_div_set_src_div()`.

## Control Flow
- Drivers instantiate the struct with RCGR field widths and shifts, then rely on `clk-regmap-mux-div.c` to search rates and program combined updates atomically.

## Dependencies
- Depends on `<linux/clk-provider.h>` and `clk-regmap.h`.
- Implementation behavior lives in `clk-regmap-mux-div.c`.

## Integration Points
- Fits hardware where changing source and divider must happen through one update transaction.
- The optional `pclk` and notifier fields allow owners to coordinate this clock with an upstream PLL if necessary.

## Risks
- Cached `src` and `div` fields need to stay aligned with hardware programming if external agents modify the RCGR registers.
- Incorrect `parent_map` or field widths will distort both rate search and live programming.

## Test/Build Signals
- Build-time consistency is simple and driven by successful use in controller drivers.
- Runtime correctness is visible through proper parent reporting and rate updates.
