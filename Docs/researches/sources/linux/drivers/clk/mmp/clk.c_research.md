# Research: sources/linux/drivers/clk/mmp/clk.c

## Purpose
- Supplies the shared utility layer used by MMP-family clock drivers to allocate onecell providers and bulk-register common clock types.

## Important APIs/Data Structures
- `mmp_clk_init()` allocates the `clk_table`, fills `struct clk_onecell_data`, and calls `of_clk_add_provider()`.
- `mmp_register_fixed_rate_clks()`, `mmp_register_fixed_factor_clks()`, `mmp_register_general_gate_clks()`, `mmp_register_gate_clks()`, `mmp_register_mux_clks()`, and `mmp_register_div_clks()` register descriptor arrays one entry at a time.
- `mmp_clk_add()` inserts an already-created clock into a checked slot of `struct mmp_clk_unit`.

## Control Flow
- Each bulk-registration helper loops over its descriptor array, calls the relevant clock-framework or MMP-specific registration routine, logs errors, and stores successful clocks by ID when the descriptor provides one.
- `mmp_clk_add()` validates both pointer validity and clock ID bounds before updating the table.

## Dependencies
- Uses OF clock provider helpers, slab allocation, `clk-provider`, and local type definitions from `clk.h`.

## Integration Points
- All MMP/PXA SoC clock setup files call into this helper layer instead of hand-writing repeated registration loops.

## Risks
- `mmp_clk_init()` returns silently on allocation failure after leaving the DT node without a provider.
- Descriptor entries with ID `0` are intentionally not stored, so callers must understand the convention and use explicit `mmp_clk_add()` where necessary.

## Test/Build Signals
- Build signal: common support object with no standalone driver entry.
- Runtime signal: per-clock registration failures are logged with the helper name and clock name, which is the main diagnostic surface for descriptor issues.
