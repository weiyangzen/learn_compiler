# Research: sources/linux/drivers/clk/qcom/dispcc-sdm845.c

## Purpose
This file implements the Qualcomm display clock controller driver for the SDM845 display subsystem. It describes the DISP_CC clock tree, reset lines, and the single MDSS power domain so the common Qualcomm clock framework can expose display clocks to DRM, DSI, and DP consumers.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` models the on-controller Fabia PLL that feeds high-rate display domains.
- `struct clk_rcg2` instances such as `disp_cc_mdss_mdp_clk_src`, `disp_cc_mdss_dp_link_clk_src`, and `disp_cc_mdss_pclk{0,1}_clk_src` define root clock generators, parent muxes, and frequency tables.
- `struct clk_branch` instances expose gateable leaf clocks for AHB, AXI, byte, DP, ESC, MDP, RSCC, rotator, and pixel outputs.
- `struct clk_regmap_div` instances `disp_cc_mdss_byte{0,1}_div_clk_src` provide byte-interface dividers.
- `struct gdsc mdss_gdsc` describes the MDSS power domain at `0x3000` with hardware control and GDSCR polling.
- `struct qcom_cc_desc disp_cc_sdm845_desc` binds the clock array, reset map, GDSC list, and regmap configuration for `qcom_cc_really_probe()`.
- Key framework APIs are `qcom_cc_map()`, `clk_fabia_pll_configure()`, `regmap_update_bits()`, and `qcom_cc_really_probe()`.

## Control flow
The file is mostly declarative: parent maps and frequency tables define allowable upstream sources, then RCGs and branch clocks are wired into the exported `disp_cc_sdm845_clocks` table. At probe time, `disp_cc_sdm845_probe()` maps the controller registers with `qcom_cc_map()`, prepares a local PLL config override, programs `disp_cc_pll0` with `clk_fabia_pll_configure()`, enables hardware clock gating for DSI and MDP clocks via `regmap_update_bits(regmap, 0x8000, 0x7f0, 0x7f0)`, and finally hands registration to `qcom_cc_really_probe()`. Device matching is handled by `disp_cc_sdm845_match_table` and the module is registered through `module_platform_driver()`.

## Dependencies
- Linux common clock framework headers and Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT binding identifiers from `dt-bindings/clock/qcom,dispcc-sdm845.h`.
- External clock providers named in `clk_parent_data`, including `bi_tcxo`, DSI PHY byte/DSI clocks, DP PHY link/divided clocks, and GCC display GPLL outputs.
- Regmap support for MMIO-backed register access.

## Integration points
- Exposes clock IDs consumed by downstream display components through the binding-specific indices in `disp_cc_sdm845_clocks`.
- Integrates one reset line, `DISP_CC_MDSS_RSCC_BCR`, for the RSCC block.
- Integrates one GDSC, `mdss_gdsc`, which coordinates MDSS power with clock enable flows.
- Depends on DSI and DP PHY clock producers being registered so byte, pixel, and link clocks can resolve their parents.
- Uses the Qualcomm common clock core as the only probe and registration path; no local runtime PM layer is present in this driver.

## Risks
- The probe routine hardcodes a local PLL configuration override instead of reusing a single immutable config object, so future edits can diverge from the declared topology if only one location is updated.
- Hardware clock-gating enablement is also hardcoded to register `0x8000` and mask `0x7f0`; if the register layout changes across compatibles, this logic will silently become wrong.
- Several clocks use PHY outputs with `CLK_SET_RATE_PARENT` or parent-enable semantics, so missing or late PHY registration can cascade into rate-setting failures.
- There is no runtime PM protection in probe, which assumes the register block is safely accessible during initialization on every SDM845 deployment.

## Test/build signals
- Build-time registration signals are the `disp_cc_sdm845_match_table`, `module_platform_driver(disp_cc_sdm845_driver)`, and the complete `qcom_cc_desc` wiring.
- Probe success depends on `qcom_cc_map()` succeeding, `clk_fabia_pll_configure()` programming the PLL, and `qcom_cc_really_probe()` registering all clocks, resets, and the GDSC.
- The file contains no dedicated self-tests; validation is primarily kernel build coverage plus successful runtime probe on `qcom,sdm845-dispcc` hardware.
