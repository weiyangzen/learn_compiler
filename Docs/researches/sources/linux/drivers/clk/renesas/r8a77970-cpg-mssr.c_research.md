# Research: sources/linux/drivers/clk/renesas/r8a77970-cpg-mssr.c

## Purpose
- Implements the `r8a77970` CPG/MSSR description with a small amount of custom clock-registration logic beyond the standard Gen3 helpers.
- Defines the SoC's clocks, module gates, critical clocks, and special SD0H/SD0 divider handling.

## Important APIs/Data Structures
- `enum r8a77970_clk_types` introduces two local core-clock types for `sd0h` and `sd0`.
- `cpg_sd0h_div_table[]` and `cpg_sd0_div_table[]` define the register-programmed divisor mappings used by the custom clocks.
- `r8a77970_core_clks[]` models the reduced Gen3 tree with `r` directly sourced from `extalr`, plus RPC, CANFD, MSO, CSI0, and SD clocks.
- `r8a77970_mod_clks[]` and `r8a77970_crit_mod_clks[]` provide the MSSR gate inventory.
- `r8a77970_cpg_clk_register()` is a local override that handles the SoC-specific SD divider clocks.
- `r8a77970_cpg_mssr_info` exports the final metadata.

## Control Flow
- `r8a77970_cpg_mssr_init()` reads mode pins, selects one of eight PLL profiles, and calls `rcar_gen3_cpg_init()`.
- During clock registration, the common layer calls `r8a77970_cpg_clk_register()` for each core clock.
- For `CLK_TYPE_R8A77970_SD0H` and `CLK_TYPE_R8A77970_SD0`, the override registers a divider-table clock on `CPG_SD0CKCR`; all other types fall back to `rcar_gen3_cpg_clk_register()`.
- Module clocks are then exposed through the standard MSSR path.

## Dependencies
- In addition to `renesas-cpg-mssr.h` and `rcar-gen3-cpg.h`, the file depends on `rcar-cpg-lib.h` and `<linux/clk-provider.h>` for direct divider-clock registration.
- Uses `rcar-rst.h` and `dt-bindings/clock/r8a77970-cpg-mssr.h`.

## Integration Points
- The local registration override is the key integration point: it extends rather than replaces the generic Gen3 registration path.
- SD IF device support depends on the divider tables matching the hardware encoding in `CPG_SD0CKCR`.
- The exported metadata continues to fit the shared Renesas CPG/MSSR interface despite the local special case.

## Risks
- The custom `clk_register_divider_table()` path is more error-prone than pure table-driven metadata because it must match register bit layout and divider encodings exactly.
- If parent lookup fails in the custom path, SD clock registration breaks independently from the rest of the core clocks.
- The mixed custom/generic registration path makes regressions more likely when shared APIs evolve.

## Test/Build Signals
- Build signal is successful compilation with `rcar-cpg-lib.h` and direct clock-provider API usage.
- Runtime validation should specifically exercise SD IF clock rates, since that is the custom behavior in this file.
- Additional signals are successful registration of timer, RPC, CSI, CANFD, and serial/peripheral clocks.
