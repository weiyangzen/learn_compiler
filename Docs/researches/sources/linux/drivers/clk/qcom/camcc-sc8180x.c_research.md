# Research: sources/linux/drivers/clk/qcom/camcc-sc8180x.c

## Purpose
This file implements the CAM_CC driver for Qualcomm SC8180X. It publishes the SC8180X camera subsystem clock topology, reset lines, and GDSC power domains to the Linux common clock framework and Qualcomm power-domain helpers so the rest of the camera stack can manage buses, PHY timers, IFEs, IPEs, JPEG, LRME, ICP, FD, and MCLK outputs through standard kernel interfaces.

## Important APIs/Data Structures
- `struct clk_alpha_pll` plus `struct alpha_pll_config` define seven PLLs built from Trion and Regera register layouts. Unlike SC7280, the PLL config pointers are embedded directly in some PLL definitions and also collected in `cam_cc_sc8180x_plls[]`.
- `struct clk_rcg2` roots are backed by `struct freq_tbl` tables for the major functional domains. This variant has broader coverage than SC7280, including four CCI clocks, four full IFE paths, four IFE-lite paths, two IPE AHB/AXI blocks, and dedicated FD clocks.
- `struct clk_branch` exposes the leaf clock gates. One branch uses `BRANCH_HALT_VOTED`, and many leaves set `CLK_SET_RATE_PARENT` so rate requests can traverse back into the selected source.
- `struct gdsc` instances model the SC8180X camera power domains: `titan_top_gdsc`, `bps_gdsc`, `ife_{0,1,2,3}_gdsc`, and `ipe_{0,1}_gdsc`. All are configured with `POLL_CFG_GDSCR`.
- `struct qcom_reset_map cam_cc_sc8180x_resets[]` exports reset control offsets for camera engines, CSI PHYs, MCLK blocks, and auxiliary processing units.
- `struct qcom_cc_driver_data cam_cc_sc8180x_driver_data` supplies extra metadata to the generic probe path: the alpha PLL list and the critical CBCR registers that must remain handled specially.
- `struct qcom_cc_desc cam_cc_sc8180x_desc` is the central descriptor tying together regmap config, clocks, resets, GDSCs, RPM usage, and driver data.

## Control Flow
1. The platform bus matches `qcom,sc8180x-camcc` through `cam_cc_sc8180x_match_table`.
2. `cam_cc_sc8180x_probe()` does not manually program hardware. It delegates immediately to `qcom_cc_probe(pdev, &cam_cc_sc8180x_desc)`.
3. The generic Qualcomm probe path uses the descriptor to map registers, program the listed alpha PLLs from `driver_data`, preserve or manage the critical CBCRs, register the clock provider, expose resets, and register the GDSCs.
4. After registration, downstream camera, interconnect, and sensor drivers request SC8180X CAM_CC resources through dt-binding IDs and reset IDs instead of touching registers directly.

## Dependencies
- Linux common clock framework and Qualcomm helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, `reset.h`.
- Device tree IDs from `dt-bindings/clock/qcom,sc8180x-camcc.h`.
- Generic Qualcomm CC probe support, especially `qcom_cc_probe()`, driver-data based PLL setup, and reset-controller registration.
- RPM-backed integration is enabled through `.use_rpm = true`, so the driver depends on the surrounding Qualcomm power/control stack honoring that path.

## Integration Points
- This driver exposes a large clock namespace through `cam_cc_sc8180x_clocks[]`, including CAMNOC, CPAS, FD, ICP, four IFEs, four IFE-lite blocks, two IPE blocks, JPEG, LRME, CSI PHY timers, and eight master clocks.
- Reset consumers integrate through `cam_cc_sc8180x_resets[]`; this is one of the major differences from SC7280, which does not publish a reset map here.
- Power-domain consumers integrate through the eight GDSCs collected in `cam_cc_sc8180x_gdscs[]`, all ultimately rooted in `titan_top_gdsc`.
- The `cam_cc_sc8180x_critical_cbcrs` list singles out `CAM_CC_GDSC_CLK` and `CAM_CC_SLEEP_CLK`, signaling to the generic framework that these gates need special handling during registration/runtime.
- Parent clock references use DT indices such as `DT_BI_TCXO`, `DT_SLEEP_CLK`, and `DT_IFACE`, so the SoC clock controller is tightly coupled to the surrounding clock providers declared in device tree.

## Risks
- The file relies more heavily on generic `qcom_cc_probe()` behavior than SC7280 or SC8280XP, so changes in the helper’s expectations for `driver_data`, critical CBCRs, or RPM usage can break this driver without local code changes.
- Because resets, clocks, and GDSCs all share one descriptor, a mistaken enum-to-array mapping can affect multiple kernel subsystems at once.
- The presence of `BRANCH_HALT_VOTED` and critical CBCR handling means some branches are expected to be shared or always-on; incorrect modifications could cause subtle boot-time or runtime deadlocks rather than immediate probe failures.
- All listed GDSCs use `POLL_CFG_GDSCR`; if the hardware or firmware contract changes, the polling semantics could become invalid and cause timeouts during power transitions.
- The wide hardware surface area in this file increases maintenance risk: adding or removing one camera block requires consistent updates across freq tables, branches, reset maps, and exported arrays.

## Test/Build Signals
- Build success depends on the SC8180X CAM_CC dt-binding header and the generic Qualcomm CC infrastructure that supports `qcom_cc_probe()` with driver data and RPM-aware descriptors.
- Runtime success should show the driver binding to `qcom,sc8180x-camcc`, all declared clocks registering, reset-controller interfaces appearing, and the GDSCs becoming available to camera consumers.
- Functional validation should exercise at least one clock and one reset from each major domain family: BPS, CAMNOC, CCI, FD, ICP, IFE, IFE-lite, IPE, JPEG, LRME, CSI PHY, and MCLK.
- Since much of the hardware initialization is delegated, regressions can hide in generic helper code; validating only local compilation is insufficient for confidence.
