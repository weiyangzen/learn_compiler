# Research: sources/linux/drivers/clk/renesas/r8a77990-cpg-mssr.c

## Purpose
- Implements the `r8a77990` clock/reset description for the Renesas CPG/MSSR framework.
- Uses a custom fixed-PLL0 style similar to other compact Gen3 derivatives, with MD19-only PLL switching and E3-style helper usage.

## Important APIs/Data Structures
- `r8a77990_core_clks[]` defines fixed `.pll0` and divisors, `.pll1`/`.pll3`, PE clocking, S0-S3 buses, E3-style RPC source handling, read-only `r`, OCO, SDHI, and exported outputs such as ZA2, ZA8, and Z2.
- `r8a77990_mod_clks[]` describes the module gates, including chained audio/SCU module relationships.
- `r8a77990_crit_mod_clks[]` preserves the critical watchdog and GIC clocks.
- `cpg_pll_configs[2]` selects between two PLL3 variants keyed by mode bit 19.
- `r8a77990_cpg_mssr_info` publishes the metadata.

## Control Flow
- `r8a77990_cpg_mssr_init()` reads mode pins and converts MD19 into a 0/1 index.
- The selected PLL entry is passed directly to `rcar_gen3_cpg_init()` with `extalr` index `0`, matching this SoC's simpler input arrangement.
- The shared Gen3 registration code then materializes clocks and module gates from the metadata arrays.

## Dependencies
- Uses `renesas-cpg-mssr.h`, `rcar-gen3-cpg.h`, and `rcar-rst.h`.
- Consumes `dt-bindings/clock/r8a77990-cpg-mssr.h` for the exported DT-visible IDs.

## Integration Points
- The file integrates through the shared `struct cpg_mssr_info` contract and relies on the same E3-style helper patterns as other compact Gen3 derivatives.
- Peripheral DT nodes for SDHI, RPC, audio, serial, and display/media devices depend on the IDs implemented here.
- Audio/SCU module chaining is an integration point with the MSSR framework's parent/child module handling.

## Risks
- The manual fixed `.pll0` definition and PE-derived clocks make this file sensitive to divisor mistakes.
- Only bit 19 changes the PLL table, so a board strap issue can flip major clock ratios while leaving software unchanged.
- The chained module IDs compress the table but make debugging missing-parent mistakes harder.

## Test/Build Signals
- Static validation is successful compilation against the Gen3 helper macros and binding header.
- Runtime validation is clean clock-provider registration and expected rates for SDHI, RPC, audio, and serial/display consumers.
- There are no self-tests; validation is by boot and peripheral bring-up.
