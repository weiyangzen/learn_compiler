# Research: sources/linux/drivers/clk/renesas/rcar-gen3-cpg.h

## Purpose
Declares the Gen3-specific clock type taxonomy, convenience macros for SoC clock tables, PLL configuration payload, register constants, and the public init/register entry points used by R-Car Gen3 clock descriptions.

## Important APIs and Data Structures
- `enum rcar_gen3_clk_types` defines all Gen3 clock kinds, including `MDSEL`, `RCKSEL`, `Z`, `ZG`, `RPCSRC`, `RPC`, and `RPCD2`.
- Macros such as `DEF_GEN3_SDH`, `DEF_GEN3_SD`, `DEF_GEN3_MDSEL`, `DEF_GEN3_PE`, `DEF_GEN3_OSC`, `DEF_GEN3_RCKSEL`, and `DEF_GEN3_Z` help SoC-specific files encode complex parent/divider choices into `struct cpg_core_clk`.
- `struct rcar_gen3_cpg_pll_config` carries boot-time PLL and oscillator divider parameters.
- `CPG_RPCCKCR` and `CPG_RCKCR` are exposed for users that need register offsets.
- Prototypes export `rcar_gen3_cpg_clk_register()` and `rcar_gen3_cpg_init()`.

## Control Flow
- The header itself has no executable logic.
- Its macro design shapes later control flow in `rcar-gen3-cpg.c` by packing alternate parents and dividers into the descriptor fields that the dispatcher switch decodes.

## Dependencies
- Assumes the generic Renesas CPG/MSSR descriptor types and macros are already available to includers.
- Is tightly coupled to the switch cases and bit-packing conventions in `rcar-gen3-cpg.c`.

## Integration Points
- Included by Gen3 SoC-specific clock description sources to classify clocks and fill `cpg_core_clk` entries.
- The `SOC_BASE` marker reserves room for downstream SoC-specific extensions after the common Gen3 types.

## Risks
- The packing macros use high and low 16-bit halves for alternate parents/dividers; misuse is easy if comments are ignored.
- Any enum or macro change must stay synchronized with the dispatcher in `rcar-gen3-cpg.c` or clock registration will misbehave.

## Test and Build Signals
- Build success of Gen3 SoC clock files against this header is the main signal.
- The presence of helper macros for `RCKSEL` and RPC source variants indicates which complex cases the implementation is expected to support at runtime.
