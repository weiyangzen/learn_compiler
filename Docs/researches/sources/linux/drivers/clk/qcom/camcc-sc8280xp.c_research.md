# Research: sources/linux/drivers/clk/qcom/camcc-sc8280xp.c

## Purpose
This file implements the SC8280XP variant of Qualcomm’s camera clock controller driver. It declares the SoC-specific PLLs, source selectors, branch clocks, reset map, and GDSC hierarchy for the camera subsystem, then performs an explicit runtime-power-managed probe sequence before registering those resources with the Qualcomm common clock framework.

## Important APIs/Data Structures
- `struct clk_alpha_pll`, `struct clk_alpha_pll_postdiv`, and `struct alpha_pll_config` define eight PLLs. Most are Lucid-based with `clk_alpha_pll_lucid_5lpe_ops`, while one Zonda PLL supplies auxiliary camera rates.
- `struct parent_map`, `struct clk_parent_data`, `struct freq_tbl`, and `struct clk_rcg2` describe the selectable roots for BPS, CAMNOC, CCI, CSI PHY timers, ICP, IFE, IFE-lite, IPE, JPEG, LRME, MCLK, sleep, and XO clocks. This variant includes both `DT_BI_TCXO` and `DT_BI_TCXO_AO` parent references.
- `struct clk_branch` definitions expose the leaf gates. Many propagate rate changes upward, and `camcc_gdsc_clk` is marked critical in behavior even though the always-on handling is enforced procedurally in probe rather than via a separate descriptor field.
- `struct gdsc` models the SC8280XP power domains: `titan_top_gdsc`, `bps_gdsc`, `ife_{0,1,2,3}_gdsc`, and `ipe_{0,1}_gdsc`. BPS and both IPE GDSCs use `HW_CTRL | RETAIN_FF_ENABLE`; Titan top and IFEs keep `RETAIN_FF_ENABLE`.
- `struct qcom_reset_map camcc_sc8280xp_resets[]` exports reset offsets for the major camera engines and PHY-facing blocks.
- `struct qcom_cc_desc camcc_sc8280xp_desc` bundles the clock table, reset map, GDSCs, and regmap bounds used by registration.

## Control Flow
1. The platform driver matches `qcom,sc8280xp-camcc`.
2. `camcc_sc8280xp_probe()` enables runtime PM with `devm_pm_runtime_enable()` and synchronously powers the block with `pm_runtime_resume_and_get()` before touching registers.
3. Probe maps the register region with `qcom_cc_map()`. Failure unwinds through runtime-PM cleanup.
4. Probe explicitly programs all eight PLLs using `clk_lucid_pll_configure()` or `clk_zonda_pll_configure()`.
5. Before registration, probe forces the `CAMCC_GDSC_CLK` branch on with `qcom_branch_set_clk_en(regmap, 0xc1e4)` so critical camera power-domain control logic remains clocked.
6. Probe calls `qcom_cc_really_probe()` to register clocks, resets, and GDSCs.
7. On success, the runtime PM reference is released with `pm_runtime_put()`. On failure after the forced clock enable, probe clears bit 0 at `0xc1e4` with `regmap_update_bits()` and then performs `pm_runtime_put_sync()`.

## Dependencies
- Linux common clock and runtime PM infrastructure, including `pm_runtime_resume_and_get()` and `pm_runtime_put_sync()`.
- Qualcomm helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device tree IDs from `dt-bindings/clock/qcom,sc8280xp-camcc.h`.
- Generic Qualcomm clock-controller helpers such as `qcom_cc_map()`, `qcom_cc_really_probe()`, and `qcom_branch_set_clk_en()`.

## Integration Points
- Camera clients consume clock IDs exported through `camcc_sc8280xp_clocks[]`, which span CAMNOC, CCI, ICP, four IFEs, four IFE-lite blocks, two IPE blocks, JPEG, LRME, CSI PHY timers, and eight sensor master clocks.
- Reset consumers integrate through `camcc_sc8280xp_resets[]`, which covers the main camera engines but not the separate MCLK reset entries present in SC8180X.
- Power-domain consumers rely on `camcc_sc8280xp_gdscs[]`; all non-top domains are parented to `titan_top_gdsc`.
- Runtime PM is part of the integration contract for this SoC variant. The controller expects the device to be resumed before register access and dropped back afterward.
- The register `0xc1e4` is a key integration point because the driver manually keeps `CAMCC_GDSC_CLK` enabled during registration and explicitly clears it on error.

## Risks
- This file mixes declarative tables with imperative probe sequencing. If the manual always-on clock handling at `0xc1e4` diverges from future table definitions, the runtime state may no longer match the descriptor’s assumptions.
- Runtime PM ordering is critical; any future register access before `pm_runtime_resume_and_get()` or after the PM reference is dropped would be unsafe.
- The reset map is narrower than SC8180X’s, so consumers expecting MCLK resets from CAM_CC on this platform would not find them here.
- As with the other CAM_CC drivers, the exported clock array is large and index-driven, making dt-binding drift or array-order mistakes high-impact and hard to detect at compile time.
- GDSCs use parent relationships but minimal local comments, so future modifications risk breaking power sequencing across BPS, IPE, and IFE domains if the hierarchy is changed casually.

## Test/Build Signals
- Build success requires runtime PM support, the SC8280XP CAM_CC dt-binding header, and the Qualcomm common clock infrastructure providing the helper functions used in probe.
- A healthy runtime probe should show successful runtime resume, regmap mapping, PLL programming, clock registration, and a balanced PM release.
- Failure-path validation matters here because the probe has explicit unwind logic: `CAMCC_GDSC_CLK` should be cleared and the PM reference dropped if registration fails after the manual enable.
- Functional testing should verify that clocks from representative domains can be enabled, resets can be asserted/deasserted, and the Titan top plus child GDSCs transition correctly under camera workload.
