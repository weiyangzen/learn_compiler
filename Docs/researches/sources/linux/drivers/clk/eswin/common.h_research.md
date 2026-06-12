# Research: sources/linux/drivers/clk/eswin/common.h

## Purpose
This header defines the ESWIN clock-descriptor language: shared structs, enum values, helper prototypes, and macros used to describe clock trees and call into the common helper implementation.

## Important APIs/Data Structures
- `struct eswin_clock_data` is the provider-wide runtime container.
- Descriptor structs include `eswin_divider_clock`, `eswin_fixed_rate_clock`, `eswin_fixed_factor_clock`, `eswin_gate_clock`, `eswin_mux_clock`, `eswin_pll_clock`, `eswin_clk_pll`, and `eswin_clk_info`.
- `enum eswin_clk_type` distinguishes mixed-table entries for `eswin_clk_register_clks()`.
- Macros such as `ESWIN_DIV`, `ESWIN_DIV_TYPE`, `ESWIN_FACTOR`, `ESWIN_FACTOR_TYPE`, `ESWIN_FIXED`, `ESWIN_GATE`, `ESWIN_GATE_TYPE`, `ESWIN_MUX`, `ESWIN_MUX_TBL`, `ESWIN_MUX_TYPE`, and `ESWIN_PLL` compress clock-table definitions.

## Control Flow
- No runtime logic lives in this file; it provides the compile-time format used by `clk.c` and `clk-eic7700.c`.
- Mixed-type tables carry both an ID and a parent ID, allowing the helper layer to resolve parent `clk_hw` pointers incrementally.

## Dependencies
- Depends on common clock framework types, platform-device forward declarations, and low-level bit macros.
- Shared by both generic ESWIN helpers and SoC-specific providers.

## Integration Points
- The macros are the primary authoring interface for EIC7700 clock tables.
- Function prototypes define the public helper ABI exported from `clk.c`.
- `ESWIN_PRIV_DIV_MIN_2` extends generic divider semantics and is consumed by custom divider ops.

## Risks
- Macro-heavy descriptors make topology definitions concise but easy to misuse; parent IDs, widths, and flags are all runtime-significant.
- `struct eswin_clk_info` unions require the `type` tag and payload to stay synchronized.

## Test/Build Signals
- Header validation is indirect via successful compilation of `clk.c` and `clk-eic7700.c`.
- Wrong macro arguments typically surface as malformed clock topology at runtime rather than compile-time type errors.
