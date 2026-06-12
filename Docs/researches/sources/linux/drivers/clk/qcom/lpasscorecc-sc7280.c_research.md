# Research: sources/linux/drivers/clk/qcom/lpasscorecc-sc7280.c

## Purpose
Implements the SC7280 LPASS core clock controller and its HM power-domain companion. It exports a Lucid-PLL-based core clock tree and a separate GDSC-only registration for the HM block.

## Important APIs/data structures
- `lpass_core_cc_sc7280_clocks[]` exports core clocks such as `CORE_CLK`, `DIG_PLL`, external interfaces, LPM clocks, and sysnoc mport clock.
- `lpass_core_cc_lpass_core_hm_gdsc` is the single HM power domain and is exported through `lpass_core_hm_sc7280_desc`.
- `lpass_core_cc_sc7280_regmap_config` is reused for both the clock-controller and HM views by changing `.name` and `.max_register` at probe time.
- `clk_lucid_pll_configure()` programs the main LPASS core PLL.

## Control flow
`lpass_core_cc_sc7280_probe()` sets the regmap window for the full core CC block, maps registers with `qcom_cc_map()`, configures the Lucid PLL, and registers the clock controller with `qcom_cc_really_probe()`. `lpass_hm_core_probe()` retargets the same regmap config to the small HM register window and registers the GDSC-only view through `qcom_cc_probe_by_index(pdev, 0, desc)`. Both drivers are registered during `subsys_initcall()`.

## Dependencies
- Qualcomm clock framework for Lucid PLLs, branches, RCGs, dividers, GDSCs, and common helpers.
- SC7280 LPASS core and HM DT bindings.
- No explicit runtime-PM logic is used in this file.

## Integration points
- Exposes one full LPASS core clock provider and one HM GDSC provider.
- Uses resource index 0 for the HM registration path and a direct map for the full core CC block.
- Depends on parent clocks defined by the static parent-data tables earlier in the file.

## Risks
- The mutable shared regmap config again makes probe ordering significant.
- The lack of explicit runtime PM compared with some sibling LPASS drivers means access assumptions are platform-dependent.
- The PLL configuration is simple in control flow but central to all downstream rates, so errors have broad impact.

## Test/build signals
- Build success requires SC7280 LPASS core bindings and Lucid PLL support.
- Runtime validation should probe both the full core-CC compatible and the HM compatible.
- Successful bring-up is indicated by PLL configuration succeeding and both provider registrations completing.
