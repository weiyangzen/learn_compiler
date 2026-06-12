# Research: sources/linux/drivers/clk/renesas/rcar-gen4-cpg.h

## Purpose
Declares the Gen4-specific clock type system, SoC-table helper macros, PLL configuration structure, key register offsets, and public init/register entry points for R-Car Gen4 clock descriptions.

## Important APIs and Data Structures
- `enum rcar_gen4_clk_types` extends the common taxonomy with `PLL_F8_25`, `PLL_V8_25`, `PLL_F9_24`, `PLL_V9_24`, `SDSRC`, and the standard SD/RPC/MDSEL/Z families.
- Macros such as `DEF_GEN4_SDH`, `DEF_GEN4_SD`, `DEF_GEN4_MDSEL`, `DEF_GEN4_OSC`, `DEF_GEN4_PLL_*`, and `DEF_GEN4_Z` help SoC-specific tables encode the right `core->type` and payload fields.
- `struct rcar_gen4_cpg_pll_config` carries extal, PLL1, PLL5, and oscillator predivider information.
- Register constants for SD/CAN/MSIOF/CSI/DSI external clocks are exported.
- Prototypes expose `rcar_gen4_cpg_clk_register()` and `rcar_gen4_cpg_init()`.

## Control Flow
- The header contains no runtime logic.
- Its macros determine how SoC-specific core clock descriptors are packed so that `rcar_gen4_cpg.c` can dispatch and interpret them correctly.

## Dependencies
- Depends on the generic Renesas CPG/MSSR descriptor model used by SoC-specific Gen4 clock files.
- Is tightly coupled to the implementation in `rcar-gen4-cpg.c`, especially around the fractional PLL type enum.

## Integration Points
- Included by Gen4 SoC clock description files that need access to the type enum and helper macros.
- The register offset defines let SoC-specific descriptions reference standard Gen4 peripheral clock registers consistently.

## Risks
- Fractional PLL support spans several enum values; any mismatch between header type codes and implementation cases would break registration.
- Helper macros hide packed-field details, which is convenient but makes mistakes harder to see in downstream SoC tables.

## Test and Build Signals
- Main build signal is successful compilation of Gen4 SoC clock descriptions against this interface.
- The exposed register constants and fractional PLL helper macros are the clearest indicators of the feature surface expected at runtime.
