# Research: sources/linux/drivers/clk/uniphier/clk-uniphier.h

## Purpose
This header defines the declarative clock description format for Socionext UniPhier clock drivers. It does not implement clocks itself; it standardizes how board or SoC-specific tables describe CPU gear, fixed factor, fixed rate, gate, and mux clocks.

## Important APIs/Data Structures
- `enum uniphier_clk_type` classifies each clock entry for dispatcher code elsewhere.
- `struct uniphier_clk_*_data` variants hold type-specific parameters such as parent names, register offsets, masks, fixed multipliers, and gate bits.
- `struct uniphier_clk_data` is the tagged union used by SoC clock tables.
- Macros such as `UNIPHIER_CLK_CPUGEAR()`, `UNIPHIER_CLK_FACTOR()`, and `UNIPHIER_CLK_GATE()` build table entries with consistent initialization.
- Registration prototypes like `uniphier_clk_register_mux()` and `uniphier_clk_register_gate()` expose the implementation hooks consumed by platform drivers.

## Control Flow
- Static SoC tables include this header and declare arrays of `struct uniphier_clk_data`.
- Runtime code can iterate those arrays, branch on `type`, and call the matching `uniphier_clk_register_*()` helper.
- The divider convenience macros expand into additional fixed-factor entries, so table parsing treats them the same as handwritten entries.

## Dependencies
- Depends on forward-declared `struct device`, `struct regmap`, and `struct clk_hw`, so implementations can stay in separate C files.
- Assumes the common clock framework and regmap-backed register access in the implementation layer.

## Integration Points
- External arrays such as `uniphier_ld4_sys_clk_data[]` and `uniphier_pxs3_sys_clk_data[]` are declared here for use by per-SoC setup code.
- Register helpers accept `struct regmap *`, which ties this interface to syscon or MMIO-backed clock controller drivers.

## Risks
- Parent arrays are bounded by fixed constants; table authors must keep `num_parents` consistent with those limits.
- `idx` can be `-1` for helper entries like generated dividers, so consumers must not assume every entry maps to a hardware index.
- The header only describes clocks; mismatches between tables and implementation logic will not be caught here.

## Test/Build Signals
- There are no tests or build rules in this file.
- Build success depends on downstream C files including this header and defining the declared SoC clock tables and register helpers.
