# Research: sources/linux/drivers/clk/qcom/camcc-sm8150.c

## Purpose
This file implements the SM8150 camera clock controller. It declares the camera clock topology, configures five PLLs spanning TRION and REGERA families, exposes a broad reset map and multiple GDSCs, and registers the controller only after runtime power has been enabled for the CAM_CC block.

## Important APIs/Data Structures
- `struct clk_alpha_pll` defines five PLLs: TRION-based `cam_cc_pll0`, `pll1`, `pll3`, `pll4`, and REGERA-based `cam_cc_pll2`.
- `struct clk_alpha_pll_postdiv` exports the even/odd or main outputs used as parents for downstream RCGs. This file uses post-dividers heavily rather than fixed-factor wrappers.
- `struct clk_rcg2` entries model the large set of root generators for camera interconnect, CCI, CPAS, CSI PHY timers, FD, ICP, IFE, IPE, JPEG, LRME, MCLK, and slow AHB paths. Many use `clk_rcg2_shared_ops` plus `CLK_SET_RATE_PARENT`.
- `struct clk_branch` entries gate functional clocks to individual hardware blocks.
- `struct gdsc` defines `titan_top_gdsc`, `bps_gdsc`, `ife_0_gdsc`, `ife_1_gdsc`, `ipe_0_gdsc`, and `ipe_1_gdsc`, all using `POLL_CFG_GDSCR`.
- `struct qcom_reset_map cam_cc_sm8150_resets[]` exports a wide reset surface, including CAMNOC, CCI, CPAS, CSI PHYs, FD, ICP, IFE, IFE_LITE, IPE, JPEG, LRME, and MCLK blocks.
- `struct qcom_cc_desc cam_cc_sm8150_desc` ties together clocks, resets, GDSCs, and the regmap configuration.

## Control Flow
1. Static definitions encode the entire hardware description: VCO ranges, per-PLL configuration words, post-dividers, mux mappings, rate tables, RCGs, branches, GDSCs, and reset offsets.
2. `cam_cc_sm8150_probe()` first enables runtime PM with `devm_pm_runtime_enable()`.
3. Probe then powers the device with `pm_runtime_resume_and_get()`. This is the key difference from simpler CAM_CC drivers: register access is treated as power-dependent.
4. Only after runtime resume does probe call `qcom_cc_map()` to obtain the regmap view of the CAM_CC registers.
5. Probe programs the PLLs with family-specific helpers: `clk_trion_pll_configure()` for PLL0/1/3/4 and `clk_regera_pll_configure()` for PLL2.
6. Probe forces `cam_cc_gdsc_clk` on with `qcom_branch_set_clk_en(regmap, 0xc1e4)` before registration.
7. `qcom_cc_really_probe()` registers the descriptor, after which probe drops the runtime PM reference with `pm_runtime_put()` and returns the registration result.

## Dependencies
- Linux runtime PM plus Qualcomm clock infrastructure: `pm_runtime.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT clock ids from `dt-bindings/clock/qcom,sm8150-camcc.h`.
- `regmap` configuration covers 32-bit registers up to `0xe004`.
- Runtime PM integration means this driver depends on a usable power domain or interconnect path before touching CAM_CC registers.

## Integration Points
- Exposes clocks to nearly every major SM8150 camera hardware block, including lite and full IFE paths, image front-end engines, interconnect, and sensor MCLKs.
- Exposes reset controls to reset-controller consumers, making the index ordering in the DT binding part of the external contract.
- Integrates with generic power domains through titan top and child GDSCs.
- Integrates with system runtime PM, unlike the older or simpler CAM_CC drivers in this subset.

## Risks
- Runtime PM ordering is critical. Any future register access added before `pm_runtime_resume_and_get()` would be unsafe.
- Probe must balance PM references on both success and failure paths. The existing map-failure branch handles this explicitly; future edits can easily regress it.
- The always-on `cam_cc_gdsc_clk` write is another hidden dependency that could break power-domain operation if removed.
- Multiple PLL families and a wide reset map make this file sensitive to copy/paste mistakes across helper types or reset offsets.
- Shared-RCG disable semantics matter here too; many RCGs use `clk_rcg2_shared_ops`, so disable-path behavior is part of functional correctness, not just rate setting.

## Test/Build Signals
- Build signal: compilation requires matching SM8150 DT binding ids and availability of runtime PM, reset framework, and Qualcomm PLL helper support.
- Probe-time signal: runtime PM enable/resume must succeed before mapping registers, and both regmap mapping and PLL programming must complete before registration.
- Functional signal: successful registration should expose clocks, resets, and GDSCs, while `cam_cc_gdsc_clk` remaining forced on supports stable camera power sequencing.
- There are no dedicated unit tests in the file; meaningful validation is kernel build success plus runtime camera initialization on SM8150 hardware with PM, reset, and GDSC flows exercised.
