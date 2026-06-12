# Research: sources/linux/drivers/clk/qcom/dispcc-sc8280xp.c

## Purpose
This driver implements the SC8280XP display clock controller, with support for two separate compatible instances (`dispcc0` and `dispcc1`). Each instance has its own clock table and GDSCs but shares the same register model, reset layout, and probe logic. The topology is significantly larger than the other listed drivers because it covers multiple DP and DSI paths and three PLLs per display controller.

## Important APIs and data structures
- `struct clk_alpha_pll` objects `disp[0|1]_cc_pll0`, `pll1`, and `pll2` plus `struct clk_alpha_pll_postdiv disp[0|1]_cc_pll1_out_even` define three Lucid 5LPE PLL-derived sources for each controller instance.
- Separate `disp0_cc_parent_data_*` and `disp1_cc_parent_data_*` arrays let the same parent-map templates point at instance-specific PLL objects while sharing the same external DT-indexed PHY inputs.
- A very large set of `struct clk_rcg2`, `struct clk_regmap_div`, and `struct clk_branch` objects define byte, DP TX aux/link/pixel, MDP, pclk, sleep, XO, and other MDSS clocks for each instance.
- `disp0_cc_sc8280xp_clocks[]` and `disp1_cc_sc8280xp_clocks[]` are separate clock lookup tables keyed by the same DT binding IDs.
- `disp0_mdss_gdsc`, `disp1_mdss_gdsc`, `disp0_mdss_int2_gdsc`, and `disp1_mdss_int2_gdsc` expose per-instance display power domains.
- `disp0_cc_sc8280xp_desc` and `disp1_cc_sc8280xp_desc` are two `qcom_cc_desc` descriptors selected from OF match data.
- Probe uses runtime PM helpers: `devm_pm_runtime_enable()`, `devm_pm_clk_create()`, `pm_clk_add()`, `pm_runtime_resume_and_get()`, then `qcom_cc_map()`, three `clk_lucid_pll_configure()` calls via `clkr_to_alpha_clk_pll()`, and `qcom_cc_really_probe()`.

## Control flow
The bulk of the file defines a duplicated-but-instance-specific clock topology. At probe time, `disp_cc_sc8280xp_probe()` chooses the correct descriptor via `device_get_match_data()`. It then enables runtime PM, creates a PM clock container, attaches the unnamed interface clock with `pm_clk_add(&pdev->dev, NULL)`, resumes the device, maps registers, configures the three PLLs referenced by the selected descriptor, and registers the clock controller through `qcom_cc_really_probe()`. After successful registration it force-enables the XO branch at `0x605c`, then drops the runtime PM reference on exit. This is the most operationally complex probe path among the listed files because clock-controller registration is wrapped in explicit power-management sequencing.

## Dependencies
- Qualcomm clock framework headers plus Linux PM support: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, `reset.h`, `linux/pm_clock.h`, and `linux/pm_runtime.h`.
- DT IDs from `dt-bindings/clock/qcom,dispcc-sc8280xp.h`.
- External parent providers referenced by DT index: TCXO, sleep clock, DP0-3 PHY link/VCO-div clocks, and DSI0/1 PHY byte/dsi outputs.
- Runtime PM and PM-clock infrastructure in addition to the generic Qualcomm CC helpers.

## Integration points
- Matches two compatibles: `qcom,sc8280xp-dispcc0` and `qcom,sc8280xp-dispcc1`, each selecting a different descriptor.
- Exposes two reset lines shared by both instances and two GDSCs per instance (`MDSS_GDSC` and `MDSS_INT2_GDSC`).
- Depends on the platform device having an interface clock that can be acquired through `pm_clk_add(..., NULL)`.
- Keeps the XO branch always enabled after registration, indicating a persistent root-clock requirement.
- Uses instance-specific clock tables while sharing common probe code, which is a key integration pattern for multi-display-controller SoCs.

## Risks
- The duplicated instance model increases maintenance risk: a fix in one clock table or parent-data set must be mirrored carefully for the other instance.
- Probe is sensitive to runtime PM ordering. Failure to resume the device before register access or mismatched PM put/get calls would break registration or suspend behavior.
- `pm_clk_add(&pdev->dev, NULL)` implicitly relies on a default interface clock naming contract; DT or driver changes could break that lookup in non-obvious ways.
- Raw XO branch enablement after registration bypasses ordinary consumer accounting.
- With three PLLs and many DP/DSI inputs, parent-map mistakes can create transport-specific failures that only appear on one instance or one output path.

## Test/build signals
- Build signal is successful compilation with PM runtime support and registration as `disp_cc-sc8280xp`.
- Probe signal requires runtime PM enablement, PM clock acquisition, successful resume, regmap mapping, all three PLL configurations, and `qcom_cc_really_probe()` success.
- The OF table carrying per-compatible `.data` pointers is a strong structural signal that both `dispcc0` and `dispcc1` should be exercised independently.
- No in-file tests exist; practical validation should include both display-controller instances, suspend/resume, and multiple DP/DSI output combinations.
