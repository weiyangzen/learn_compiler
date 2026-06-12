# Research: sources/linux/drivers/clk/qcom/dispcc-glymur.c

## Purpose
This file defines the display clock controller for the Qualcomm Glymur platform. Like the Eliza driver, it statically describes DISP_CC PLLs, mux parents, RCG sources, dividers, branch clocks, resets, and GDSCs, but with Glymur-specific display/DP/DSI topology and register bounds.

## Important APIs/data structures
- Two platform PLLs, `disp_cc_pll0` and `disp_cc_pll1`, both using the `TAYCAN_EKO_T` alpha PLL type and Glymur-specific configurations.
- Parent-map and parent-data arrays that connect display sources to BI TCXO, sleep clock, standalone PHY PLL clocks, DP PHY clocks, DSI PHY outputs, and local PLL outputs.
- `struct clk_rcg2` instances for ESYNC, AHB, byte, DP TX aux/link/pixel, ESC, MDP, PCLK, VSYNC, OSC, sleep, and XO sources.
- `struct clk_regmap_div` instances for byte clocks and both DP link and DPIN divider stages.
- `struct clk_branch` leaves for MDSS, DP TX, RSCC, pixel, and support clocks.
- GDSCs `disp_cc_mdss_core_gdsc` and `disp_cc_mdss_core_int2_gdsc`, reset map `disp_cc_glymur_resets`, and controller descriptor `disp_cc_glymur_desc`.

## Control flow
- The file is primarily a hardware description expressed as static data structures consumed by generic clock ops.
- `disp_cc_glymur_probe()` delegates all imperative initialization to `qcom_cc_probe()` with the Glymur descriptor.
- Shared probe code maps the MMIO region, configures both PLLs, enables critical CBCRs, registers resets and GDSCs, registers each regmap-backed clock, and adds the OF clock provider.
- Unlike Eliza, Glymur does not define an extra `clk_regs_configure` hook; its driver data only supplies PLLs and critical branch CBCRs.
- After probe, runtime behavior is driven by the ops attached to the individual PLL, RCG, divider, and branch clock objects.

## Dependencies
- QCOM clock-controller helper libraries for PLLs, branches, RCGs, regmap dividers/muxes, GDSCs, resets, and the common probe layer.
- DT binding IDs from `dt-bindings/clock/qcom,glymur-dispcc.h`.
- Runtime PM through `.use_rpm = true` in the descriptor.

## Integration points
- External parent clocks come from BI TCXO, sleep clock, DSI PHY PLL outputs, DP PHY outputs, and standalone PHY PLL outputs referenced through the parent-data arrays.
- `disp_cc_glymur_desc` integrates this topology with the shared QCOM CC framework for registration, reset handling, and GDSC publication.
- Critical CBCRs keep the sleep and XO support clocks enabled during bring-up.
- The platform is exposed to DT through compatible `qcom,glymur-dispcc`.

## Risks
- The same static-data risks as other DISP_CC drivers apply: binding index drift, wrong parent-map selector values, and array ordering mistakes can all miswire clocks without obvious compile-time failures.
- Glymur adds extra DPIN divider and standalone PHY parent combinations, increasing the chance of topology mismatches relative to DT bindings or PHY providers.
- Because no custom register hook exists, any future platform quirk that needs direct register programming would have to be added carefully to avoid diverging from the common probe flow.
- `.use_rpm = true` again ties successful probe to runtime PM readiness and any RPM-backed dependencies.

## Test/build signals
- Build-time signal: the file is a `module_platform_driver` for `qcom,glymur-dispcc` and depends on the Glymur binding header plus the QCOM clock helper stack.
- Runtime signal: successful probe is mediated by `qcom_cc_probe()`, so failures typically surface through shared clock-controller setup rather than custom local logging.
- No file-local tests exist; useful validation is successful OF probe and correct operation of display, DP, DSI, reset, and GDSC consumers on Glymur hardware.
