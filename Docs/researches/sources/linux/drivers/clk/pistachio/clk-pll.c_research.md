# Research: sources/linux/drivers/clk/pistachio/clk-pll.c

## Purpose
Implements Pistachio PLL registration and rate control for the two GF40LP PLL styles used by the SoC: fractional and integer/LAINT.

## Important APIs/Data Structures
- `struct pistachio_clk_pll` stores the MMIO base plus an optional static rate table.
- `pll_get_params()` resolves a requested `(fref, fout)` pair against the precomputed rate table supplied in `clk-pistachio.c`.
- `pll_gf40lp_frac_*` and `pll_gf40lp_laint_*` each implement enable, disable, is-enabled, recalc, determine-rate, and set-rate logic for their hardware flavor.
- `pll_determine_rate()` walks the supplied rate table and chooses the closest lower supported rate for the current reference.
- `pll_register()` and `pistachio_clk_register_pll()` expose the generic registration path used by the SoC-specific descriptor arrays.

## Control Flow
Registration picks the correct ops table based on PLL type and whether a mutable rate table was supplied. At runtime, set-rate validates the requested output range, looks up exact precomputed divider parameters, programs the relevant reference, feedback, fraction, and post-divider fields, and optionally waits for the hardware lock bit if the PLL is already enabled.

## Dependencies
Depends on the descriptor types from `clk.h`, direct MMIO access, and CCF registration. The file assumes upstream code provides valid PLL rate tables rather than synthesizing them dynamically.

## Integration Points
Used by `clk-pistachio.c` to register MIPS, audio, RPU, system, Wi-Fi, and Bluetooth PLLs. The resulting clocks feed muxes and dividers across the rest of the Pistachio tree.

## Risks
The driver warns but does not reject several out-of-range electrical conditions such as questionable VCO and PFD values, so a bad rate table can still program hardware. Since rate selection is table-driven, unsupported but mathematically legal rates are unavailable unless a new table entry is added.

## Test/Build Signals
Compile coverage comes from Pistachio clock builds. Runtime validation should exercise both PLL flavors, confirm lock behavior, compare recalculated rates with table entries, and verify fixed-rate PLLs register with the non-settable ops as intended.
