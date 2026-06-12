# Research: sources/linux/drivers/clk/actions/owl-mux.c

## Purpose
Implements parent-selection mux clocks for Owl SoCs.

## Important APIs/Data Structures
- `owl_mux_helper_get_parent()`.
- `owl_mux_helper_set_parent()`.
- CCF hooks: `owl_mux_get_parent()`, `owl_mux_set_parent()`.
- Exported `owl_mux_ops` with `__clk_mux_determine_rate`.

## Control Flow
Get-parent reads the register, shifts and masks the mux field, and returns the selected parent index. Set-parent performs a read/modify/write to update the field. The `clk_ops` ties these hooks to CCF and uses generic mux rate determination to choose parent/rate combinations.

## Dependencies
- Regmap for MMIO access.
- Generic mux determine-rate helper `__clk_mux_determine_rate`.
- Metadata from `owl-mux.h`.

## Integration Points
- Used directly for top-level source selectors like CPU/dev/noc muxes and indirectly inside composite clocks.
- SoC files provide parent name arrays whose ordering must match the hardware encoding this file reads and writes.

## Risks
- The mask expression in `owl_mux_helper_get_parent()` uses `BIT(width) - 1`, which assumes `width` is a small bit count and never reaches undefined shift sizes.
- No regmap error handling or locking exists.
- Wrong parent array ordering in SoC files leads to valid registration but incorrect runtime source selection.

## Test/Build Signals
- Build signal is successful linkage of mux ops into the shared Owl object.
- Runtime signal is correct parent reporting and source switching for clocks with selectable inputs.
