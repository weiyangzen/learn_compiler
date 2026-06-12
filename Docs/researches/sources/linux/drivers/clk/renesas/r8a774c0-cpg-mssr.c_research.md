# Research: sources/linux/drivers/clk/renesas/r8a774c0-cpg-mssr.c

## Purpose
- Implements the `r8a774c0` clock/reset description for the Renesas CPG/MSSR framework.
- Covers a more custom Gen3-style topology with fixed PLL0 derivatives, E3-style RPC source handling, and a simplified MD19-only PLL selection rule.

## Important APIs/Data Structures
- `r8a774c0_core_clks[]` defines the core graph: fixed `.pll0` and its divisors, `.pll1`/`.pll3`, PE clocking, S0-S3 buses, E3-style RPC source selection, read-only `r`, OCO, and DT-exported outputs such as ZA2/ZA8/Z2.
- `r8a774c0_mod_clks[]` carries the peripheral gate map, including cascaded audio/SCU module relationships via `MOD_CLK_ID(...)`.
- `r8a774c0_crit_mod_clks[]` records the small always-on subset.
- `cpg_pll_configs[2]` stores the only two supported PLL layouts, selected solely from mode bit 19.
- `r8a774c0_cpg_mssr_info` advertises the full layout and callbacks.

## Control Flow
- `r8a774c0_cpg_mssr_init()` reads mode pins and reduces the result to a single-bit index with `CPG_PLL_CONFIG_INDEX(md)`.
- The selected Gen3 PLL configuration is passed directly to `rcar_gen3_cpg_init()` with no prohibited-setting guard because both table entries are valid.
- After generic initialization, `rcar_gen3_cpg_clk_register()` instantiates the core clocks and the MSSR core exposes the module clocks from the metadata table.

## Dependencies
- Depends on `renesas-cpg-mssr.h` and `rcar-gen3-cpg.h` for shared Renesas clock definitions.
- Uses reset-mode access from `linux/soc/renesas/rcar-rst.h`.
- Relies on `dt-bindings/clock/r8a774c0-cpg-mssr.h` for the DT-visible clock namespace.

## Integration Points
- The file plugs into the common Renesas clock provider through `r8a774c0_cpg_mssr_info`.
- Its E3-style helpers such as `DEF_FIXED_RPCSRC_E3` and read-only `r` clock registration align it with SoCs that derive clocks from fixed silicon behavior rather than fully programmable registers.
- Device Tree nodes for media, audio, SDHI, RPC, and serial devices depend on the clock IDs and gating data defined here.

## Risks
- The fixed `.pll0` synthesis and PE-derived clocks are more specialized than the simpler Gen3 layouts, so incorrect divisors would affect multiple high-bandwidth domains.
- Audio-related module chaining through `MOD_CLK_ID(...)` means one bad parent entry can break many leaf module clocks.
- The MD19-only PLL choice is simple, but it also means any board-level misunderstanding of that strap directly changes the whole frequency plan.

## Test/Build Signals
- Build signal is clean compilation with the E3-style helper macros and DT binding IDs in scope.
- Runtime signal is successful clock-provider registration with sane frequencies for ZA2/Z2, SDHI, RPC, and audio domains.
- This file has no embedded tests; validation is boot-time and peripheral bring-up oriented.
