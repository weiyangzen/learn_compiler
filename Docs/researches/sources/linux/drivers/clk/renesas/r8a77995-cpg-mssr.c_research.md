# Research: sources/linux/drivers/clk/renesas/r8a77995-cpg-mssr.c

## Purpose
- Describes the `r8a77995` CPG/MSSR clock topology, a compact Gen3 derivative with custom PLL0 fractions and PE-related clocks.
- Supplies the core clocks, module gates, and PLL-mode information needed by the common Renesas clock subsystem.

## Important APIs/Data Structures
- `r8a77995_core_clks[]` defines fixed `.pll0` at `250/4`, derived `.pll0d2/.pll0d3/.pll0d5`, PE clocking, S0-S3 buses, SDHI, RPC, CANFD, MSO, and an `r` clock selected via `DEF_GEN3_RCKSEL`.
- `r8a77995_mod_clks[]` enumerates the peripheral gates, including audio and SCU chains through `MOD_CLK_ID(...)`.
- `r8a77995_crit_mod_clks[]` tracks watchdog and interrupt-controller critical clocks.
- `cpg_pll_configs[2]` stores the MD19-controlled PLL1/PLL3 modes.
- `r8a77995_cpg_mssr_info` exports the metadata to the shared framework.

## Control Flow
- `r8a77995_cpg_mssr_init()` reads mode pins, extracts MD19, selects one of two PLL profiles, and calls `rcar_gen3_cpg_init()`.
- Generic registration then walks `r8a77995_cpg_mssr_info` to create core clocks and expose module gates.
- The `r` clock's runtime parent choice is encoded in the core-clock definition rather than in probe logic.

## Dependencies
- Depends on `renesas-cpg-mssr.h`, `rcar-gen3-cpg.h`, `rcar-rst.h`, and `dt-bindings/clock/r8a77995-cpg-mssr.h`.

## Integration Points
- The PE-derived clocks (`DEF_GEN3_PE`) tie this file closely to shared helper semantics for peripheral-engine clocking.
- `DEF_GEN3_RCKSEL` makes the exported `R` clock depend on both the read-only `r` divider and the OCO fallback path.
- Audio and SCU module chains integrate with the common MSSR parent/child handling.

## Risks
- The custom PLL0 ratio and PE-generated clocks are specialized enough that simple copy/edit maintenance can introduce subtle frequency bugs.
- The `R` clock selection is encoded indirectly, so regressions in shared helper behavior could alter timer/watchdog rates without local changes.
- Missing audio/SCU parent entries would disable multiple module clocks at once.

## Test/Build Signals
- Build signal is successful compilation with PE and RCKSEL helper macros in scope.
- Runtime validation should check timer/watchdog rates, SDHI/RPC behavior, and audio/SCU-dependent peripherals.
- No dedicated tests exist inside the file; hardware boot and subsystem probe logs provide coverage.
