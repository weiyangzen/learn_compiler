# Research: sources/linux/drivers/clk/renesas/r8a774a1-cpg-mssr.c

## Purpose
- Describes the RZ/G2M `r8a774a1` Clock Pulse Generator and Module Standby/Software Reset topology for the Renesas CPG/MSSR framework.
- Supplies the SoC-local core-clock tree, module-clock table, critical-module list, and PLL-mode decoding needed to expose DT clock IDs and gate/reset controls.

## Important APIs/Data Structures
- `enum clk_ids` partitions external inputs, internal PLL/divider nodes, and the module-clock ID base.
- `r8a774a1_core_clks[]` models the Gen3 tree: PLL0-PLL4, S0-S3 buses, SDHI clocks for four ports, RPC/RPCD2, HDMI, CANFD, CSI0, and the `r`/`osc` outputs.
- `r8a774a1_mod_clks[]` and `r8a774a1_crit_mod_clks[]` describe module gates and the subset that must stay available during MSSR management.
- `cpg_pll_configs[]` plus `CPG_PLL_CONFIG_INDEX()` translate mode pins into `struct rcar_gen3_cpg_pll_config` entries consumed by `rcar_gen3_cpg_init()`.
- `r8a774a1_cpg_mssr_info` is the exported contract used by the common Renesas clock driver.

## Control Flow
- Probe-time initialization calls `r8a774a1_cpg_mssr_init()`, which reads reset-mode pins through `rcar_rst_read_mode_pins()`.
- The mode word is reduced to a 4-bit index using bits 14, 13, 19, and 17, then used to select one PLL profile.
- Prohibited strap combinations are rejected when the selected profile has `extal_div == 0`, producing `-EINVAL` and a boot log.
- Successful initialization hands the chosen PLL description to `rcar_gen3_cpg_init()`, after which the generic Gen3 clock-register callback instantiates clocks from `r8a774a1_cpg_mssr_info`.

## Dependencies
- Depends on `renesas-cpg-mssr.h` for `struct cpg_mssr_info`, core/module clock macros, and MSSR glue.
- Depends on `rcar-gen3-cpg.h` for Gen3 clock types, helper macros, and `rcar_gen3_cpg_init()/rcar_gen3_cpg_clk_register()`.
- Uses `rcar-rst.h` for mode-pin access and the `dt-bindings/clock/r8a774a1-cpg-mssr.h` constants for exported DT IDs.

## Integration Points
- The file is consumed by a board or SoC match table elsewhere that binds the compatible string to `r8a774a1_cpg_mssr_info`.
- DT clients reference the exported clock IDs from the matching `dt-bindings` header; this file is the implementation behind those IDs.
- The generic MSSR layer uses the module table and critical-module list to manage clock gating and reset exposure uniformly across Renesas SoCs.

## Risks
- The PLL table is strap-sensitive; a wrong `CPG_PLL_CONFIG_INDEX()` mapping would skew the entire clock tree.
- The file hard-codes many derived divisors and register offsets for SDHI/RPC/HDMI clocks, so copy-paste mistakes would be silent until boot-time frequency validation.
- Because the module inventory is large, omissions in `mod_clks[]` can manifest as seemingly unrelated peripheral probe failures.

## Test/Build Signals
- Primary build signal is successful compilation with the Gen3 CPG helpers, DT binding IDs, and `struct cpg_mssr_info` layout.
- Boot-time signals are absence of the "Prohibited setting" error, successful common-clock registration, and peripherals receiving the expected clock providers.
- There are no self-tests in this file; practical validation comes from SoC boot logs and peripheral bring-up on `r8a774a1` boards.
