# Research: sources/linux/drivers/clk/qcom/mmcc-msm8998.c

## Purpose
This file implements the MSM8998 multimedia clock controller. Compared with older MMCC drivers, it reflects a newer display and camera topology with Fabia PLLs, DisplayPort-related clocks, and an MMCC-managed BIMC SMMU power/clock island. Its job is to register the SoC’s multimedia clocks, resets, and power domains with the common Qualcomm clock-controller framework.

## Important APIs/Data Structures
- `struct clk_alpha_pll` plus `struct clk_alpha_pll_postdiv` define Fabia-type MMPLLs (`mmpll0`, `mmpll1`, `mmpll3` through `mmpll7`, `mmpll10`) using `clk_alpha_pll_fixed_fabia_ops` and `clk_alpha_pll_postdiv_fabia_ops`. `post_div_table_fabia_even` constrains the exposed post-dividers to even-output style divisors.
- Parent maps and parent data arrays cover XO, GPLL0, GPLL0_DIV, DSI PLLs, DSI byte clocks, HDMI PLL, DisplayPort link/VCO sources, and multiple MMPLL output groups tuned for different multimedia blocks.
- `struct clk_rcg2` roots define rates for camera, display, video, rotation, FD, MNOC/VMEM, and especially DisplayPort (`dp_aux_clk_src`, `dp_crypto_clk_src`, `dp_link_clk_src`, `dp_pixel_clk_src`) and CPHY/CSIPHY support (`csiphy_clk_src`).
- `struct clk_branch` instances expose consumer-facing gates for video, MDSS including DP outputs, CAMSS including CPHY/CSIPHY branches, FD, MNOC, BIMC SMMU, and VMEM.
- `struct gdsc` instances define power domains for video top and subcores, MDSS, camera top plus VFE/CPP children, and the BIMC SMMU island.
- `struct qcom_cc_desc mmcc_msm8998_desc` packages the regmap config, clock table, reset map, and GDSC table for the shared Qualcomm registration helpers.

## Control Flow
The driver is almost entirely table-driven. After defining PLLs, muxes, roots, branches, GDSCs, and resets, `mmcc_msm8998_probe()` maps the controller registers with `qcom_cc_map()` and immediately calls `qcom_cc_really_probe()` with the static descriptor. There are no compatibility-dependent mutations and no extra register writes during probe, so initialization flow is simpler than MSM8994 and MSM8996. Runtime behavior is therefore dominated by the static topology encoded in the clock and GDSC tables.

## Dependencies
- Linux platform/module/clock/regmap headers provide the generic infrastructure.
- Qualcomm-specific helpers come from `common.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- Public clock IDs are sourced from `<dt-bindings/clock/qcom,mmcc-msm8998.h>`.
- The driver depends on `qcom_cc_map()` and `qcom_cc_really_probe()` for register mapping and bulk registration.

## Integration Points
- Device tree uses the single `qcom,mmcc-msm8998` compatible entry to bind this driver.
- Display integration is richer than in the earlier files because MDSS exports HDMI, DSI byte/escape/pixel clocks, rotation clocks, and a full DisplayPort set (`mdss_dp_link_clk`, `mdss_dp_link_intf_clk`, `mdss_dp_crypto_clk`, `mdss_dp_pixel_clk`, `mdss_dp_aux_clk`).
- Camera integration includes traditional CSI/VFE/CPP/JPEG branches plus dedicated CPHY CSID and CSIPHY clocks fed by `csiphy_clk_src`.
- Memory/interconnect integration includes MNOC, VMEM, and `bimc_smmu_*` clocks plus a dedicated `bimc_smmu_gdsc`, indicating that MMCC also mediates part of the multimedia SMMU infrastructure.
- Power-domain consumers rely on the `gdsc` hierarchy, especially video subcores under `video_top_gdsc` and camera subdomains under `camss_top_gdsc`.

## Risks
- Fabia PLL handling is entirely declarative in this file; there is no explicit per-PLL configuration sequence in probe. That keeps probe simple but increases reliance on the generic Fabia ops and preprogrammed hardware state.
- DisplayPort clocks use external parent names `dp_link_clk` and `dp_vco_clk`. If board DT or related PHY/DP providers fail to expose those parents correctly, the MDSS DP branches can register but remain nonfunctional at runtime.
- The source graph is wide and specialized. Misconfigured parent maps for DP, CSIPHY, or MMPLL groups could affect only one display/camera mode, making regressions hard to detect with shallow smoke tests.
- Reset and GDSC tables span addresses up to `0x10004`; incorrect register bounds or offset mistakes would not be caught by lightweight compile-time checks.
- Because there are no probe-time workaround writes, any silicon-specific sequencing quirk must already be handled by the generic framework or by consumers; otherwise failures may appear only under subsystem load.

## Test/Build Signals
- Build-time confidence comes from successful compilation of the large designated clock/reset/GDSC arrays against `<dt-bindings/clock/qcom,mmcc-msm8998.h>`.
- Probe success is minimal but clear: `qcom_cc_map()` must succeed and `qcom_cc_really_probe()` must register the descriptor without errors.
- Runtime signals should include successful binding of the `qcom,mmcc-msm8998` node and working MDSS HDMI/DP/DSI, CAMSS, video, FD, and BIMC SMMU clients without MMCC-related log failures.
- There are no local tests or assertions in the file, so validation depends on platform boot coverage and exercising the multimedia pipelines that consume these clocks and power domains.
