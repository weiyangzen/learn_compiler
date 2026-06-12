# Research: sources/linux/drivers/clk/qcom/camcc-sm8550.c

## Purpose
This file implements the Qualcomm camera clock controller for SM8550. It expands the SM8450-era design with more PLLs, a third CCI clock, CRE clocks, extra CSI PHY timer and CSIPHY lanes, dedicated IFE DSP source clocks, DRV clocks, dual JPEG branches, and richer power-domain timing data, while still using the common Qualcomm clock-controller probe flow.

## Important APIs/Data Structures
- Two enums define DT parent indices and internal parent selectors. SM8550 adds explicit AO parent handling in the selector list and more PLL-derived parent options than the earlier files.
- Thirteen `struct clk_alpha_pll` instances plus post-dividers form the source backbone. The file uses Lucid Ole and Rivian Ole VCO/programming models throughout.
- Large sets of `struct parent_map`, `struct clk_parent_data`, and `struct freq_tbl` arrays define source selection for BPS, CAMNOC, three CCI interfaces, CRE, eight PHY timers, CSID, ICP, three IFEs, three IFE DSP clocks, IPE, JPEG, eight MCLK outputs, QDSS, SFE0/1, sleep, slow AHB, and XO paths.
- `struct clk_branch` objects expose the gated functional clocks. Newer leaf clocks include `cam_cc_cre_clk`, `cam_cc_drv_ahb_clk`, `cam_cc_drv_xo_clk`, `cam_cc_jpeg_1_clk`, and per-IFE DSP branches.
- `struct gdsc` definitions are more detailed than the earlier files. Each power domain sets `en_rest_wait_val`, `en_few_wait_val`, and `clk_dis_wait_val`, and uses `RETAIN_FF_ENABLE` to preserve state across collapse.
- `cam_cc_sm8550_plls[]` and `cam_cc_sm8550_critical_cbcrs[]` populate `struct qcom_cc_driver_data`, letting generic probe code manage all PLLs and keep both `CAM_CC_GDSC_CLK` and `CAM_CC_SLEEP_CLK` critical.
- `struct qcom_cc_desc cam_cc_sm8550_desc` carries the register map description, clock array, resets, GDSCs, runtime-PM hinting via `use_rpm = true`, and driver data.

## Control Flow
The file’s initialization pattern is similar to SM8450 but with a broader hardware graph:
1. It declares PLLs and post-dividers for all major camera frequency domains.
2. Parent maps and frequency tables define legal source paths for each `clk_rcg2`.
3. Branch clocks expose consumer-facing gates for camera sub-blocks and support infrastructure.
4. GDSCs, resets, the exported clock array, and driver data package the static definitions for the common probe helper.

Runtime control flow is simple:
1. `cam_cc_sm8550_probe()` directly calls `qcom_cc_probe(pdev, &cam_cc_sm8550_desc)`.
2. The common helper uses the descriptor’s regmap config and driver data to map CAM_CC registers, register and initialize the listed PLLs, mark critical CBCRs, and register all clocks, resets, and power domains.

Unlike SM8450, there is no runtime variant rewrite branch. The complexity is in the breadth of the static topology rather than probe-time mutation.

## Dependencies
- Linux common clock, platform-device, module, and regmap infrastructure.
- Qualcomm dt-binding header: `<dt-bindings/clock/qcom,sm8550-camcc.h>`.
- Qualcomm helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Shared Qualcomm helper path centered on `qcom_cc_probe()` and the alpha PLL ops/register-layout tables.

## Integration Points
- Device tree integration is through `.compatible = "qcom,sm8550-camcc"`.
- DT parent indices include AO and sleep clock inputs, so binding order still matters in addition to presence.
- `cam_cc_sm8550_clocks[]` is the public export surface for a very large set of camera consumer IDs. Camera front ends, sensor interfaces, CPAS, JPEG, debug, and driver-assist blocks all consume entries from this array.
- `cam_cc_sm8550_resets[]` exports reset control for BPS, DRV, ICP, IFE0/1/2, IPE0, QDSS debug, SBI, and SFE0/1.
- The GDSC hierarchy hangs most domains under `cam_cc_titan_top_gdsc`, so integration with runtime PM and power collapse depends on that parent-child arrangement remaining correct.

## Risks
- The static object count is very high. Index drift between the dt-binding header and `cam_cc_sm8550_clocks[]` or the reset/GDSC arrays is an obvious maintenance hazard.
- Many blocks have similarly named clocks with separate source and branch nodes, plus fast-AHB, DSP, and CPAS-facing variants. It is easy to bind a consumer to the wrong clock or parent map during changes.
- SM8550 relies on critical CBCR preservation for both GDSC and sleep clocks. Regressions there could break idle, resume, or power-domain sequencing rather than causing a clean probe failure.
- The GDSC definitions now include explicit wait parameters and retention flags. Incorrect edits could create timing-sensitive power-collapse issues that only show up under sustained camera load or suspend/resume paths.
- The file mixes ordinary functional clocks with infrastructure/debug clocks such as CRE, DRV, and QDSS. Integration mistakes may surface outside nominal camera streaming tests.

## Test/Build Signals
- Build signal: the file should compile cleanly with the SM8550 dt-binding header and the Qualcomm clock helper headers it includes.
- Registration signal: the regmap must support accesses up to `0x16320`, matching `cam_cc_sm8550_regmap_config.max_register`.
- Critical-clock signal: both `CAM_CC_GDSC_CLK` and `CAM_CC_SLEEP_CLK` should remain protected after probe.
- Feature-coverage signal: successful consumer lookup and enablement should exist for SM8550-specific additions such as `CAM_CC_CCI_2_CLK`, `CAM_CC_CRE_CLK`, `CAM_CC_JPEG_1_CLK`, `CAM_CC_CSI7PHYTIMER_CLK`, and the IFE DSP clocks.
- Power signal: all child GDSCs under `cam_cc_titan_top_gdsc` should power up and collapse with their configured wait/retention parameters intact.
