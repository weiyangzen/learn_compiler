# Research: sources/linux/drivers/clk/renesas/rcar-gen2-cpg.h

## Purpose
Defines the public type codes and init/register prototypes for the R-Car Gen2 CPG implementation. It is the contract between SoC-specific Gen2 clock descriptions and the generic registration code in `rcar-gen2-cpg.c`.

## Important APIs and Data Structures
- `enum rcar_gen2_clk_types` enumerates all Gen2-specific core clock kinds: main, PLLs, Z, LB, ADSP, SDH, SD0, SD1, QSPI, and RCAN.
- `struct rcar_gen2_cpg_pll_config` carries boot-time PLL factors and optional fixed PLL0 multiplier data.
- Function declarations expose `rcar_gen2_cpg_clk_register()` and `rcar_gen2_cpg_init()`.

## Control Flow
- The header has no executable flow.
- Its practical control role is to let SoC-specific clock tables encode `core->type` values that the `rcar_gen2_cpg_clk_register()` dispatcher can interpret later.

## Dependencies
- Tied to the generic Renesas CPG/MSSR data model via the function prototypes.
- Coupled directly to the implementation details in `rcar-gen2-cpg.c`.

## Integration Points
- Included by Gen2 SoC-specific clock description files that need the Gen2 type enum and init API.
- The `pll0_mult` field documentation is important because the C source changes behavior when it is zero.

## Risks
- Any new Gen2 clock kind requires coordinated changes here and in the dispatcher switch in `rcar-gen2-cpg.c`.
- The header leaves most semantic constraints to comments, so misuse is only caught at runtime or during clock registration.

## Test and Build Signals
- Build success of Gen2 SoC clock files against this header is the primary signal.
- The comment on `pll0_mult` is operationally significant and should be preserved because it documents a fallback hardware-read path.
