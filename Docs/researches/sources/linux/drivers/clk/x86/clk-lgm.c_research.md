# Research: sources/linux/drivers/clk/x86/clk-lgm.c

## Purpose
This file describes the complete Lightning Mountain CGU topology: PLLs, branch clocks, fixed clocks, muxes, gates, and dual-divider outputs, then registers them through the generic LGM helper layer.

## Important APIs/Data Structures
- Static register offset and bit-position macros encode the LGM CGU register map.
- `pll_div[]` and `dcl_div[]` map hardware values to effective divisors.
- Parent arrays such as `pll_p[]`, `emmc_p[]`, and `cbphy_p[]` describe possible sources.
- `lgm_pll_clks[]`, `lgm_branch_clks[]`, and `lgm_ddiv_clks[]` are the core topology tables.
- `lgm_cgu_probe()` allocates the provider, acquires the syscon regmap, registers each table, and exports a one-cell provider.

## Control Flow
- Probe sizes `clk_data.hws[]` to `CLK_NR_CLKS`, then gets the regmap from the OF node.
- It registers PLLs first, then branch clocks, then dual-divider clocks.
- If all steps succeed, it installs `of_clk_hw_onecell_get` for `intel,cgu-lgm`.

## Dependencies
- Depends on syscon/regmap, DT clock binding IDs from `intel,lgm-clk.h`, and the generic helper layers in `clk-cgu.c` and `clk-cgu-pll.c`.

## Integration Points
- Supplies the descriptor tables consumed by the helper layer.
- Exports every LGM CGU clock ID expected by device tree consumers.

## Risks
- The topology is encoded entirely in large static tables, which are efficient but hard to audit.
- `CGU_GATE3` is defined to the same offset as `CGU_GATE1`, which may be intentional or a register-map bug; it deserves scrutiny because many gate entries depend on it.
- Several critical infrastructure clocks are marked `CLK_IS_CRITICAL` or `CLK_IGNORE_UNUSED`, so power-management behavior depends heavily on these flags staying correct.

## Test/Build Signals
- Build success requires `CONFIG_CLK_LGM_CGU` and the associated DT binding header.
- Runtime signal is successful registration of the one-cell provider and correct clock lookup by LGM peripheral drivers.
