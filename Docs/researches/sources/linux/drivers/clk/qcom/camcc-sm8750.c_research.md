# Research: sources/linux/drivers/clk/qcom/camcc-sm8750.c

## Purpose
This file implements the SM8750 camera clock controller driver. Like the other Qualcomm camera clock-controller sources in this subset, it is a data-heavy description of the clock tree rather than an algorithmic driver. It defines the set of PLLs, programmable root clocks, branch gates, reset lines, and camera power domains that make up the SM8750 camera subsystem, then exposes them through the Qualcomm common clock framework.

Compared with the SM8650 and X1E80100 files, this variant reflects a different camera pipeline layout. Its named blocks emphasize OFE, three TFE instances, IPE, dual ICPs, and CAMNOC paths split into real-time and non-real-time branches. That gives a good signal that the file tracks a newer or differently partitioned camera architecture even though the probe path remains minimal.

## Important APIs/Data Structures
The dominant data structures are the same Qualcomm clock-controller primitives, but their contents differ materially from the other two files:

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define seven PLLs, all using the Taycan ELU PLL family. Some expose even post-dividers, and PLL0/PLL6 also expose odd post-dividers.
- `struct parent_map` and `struct clk_parent_data` arrays define selectable upstream sources such as board clocks and PLL outputs. Several parent maps are specialized for OFE and TFE rate generators.
- `struct freq_tbl` tables define supported rates for real-time AXI, CCI, CPHY RX, CRE, CSI PHY timers, ICP 0/1, IFE lite, IPE NPS, JPEG, OFE, TFE 0/1/2, QDSS debug, sleep, slow AHB, and XO source clocks.
- `struct clk_rcg2` roots implement the programmable mux/divider stage for those sources, generally using `clk_rcg2_shared_ops`.
- `struct clk_branch` gates expose the leaf clocks used by camera consumers. These include CAMNOC NRT/RT clocks, OFE anchor/HDR/main clocks, TFE main/bayer clocks, ICP 0/1 clocks, and infrastructure AHB/XO/debug gates.
- `struct gdsc` models the camera power domains: Titan top, IPE 0, OFE, and three TFE domains.
- `struct qcom_reset_map` records reset offsets for the driver wrapper, ICP, IPE, OFE, QDSS debug, and each TFE block.
- `cam_cc_sm8750_clocks[]`, `cam_cc_sm8750_gdscs[]`, `cam_cc_sm8750_resets[]`, `cam_cc_sm8750_plls[]`, and `cam_cc_sm8750_critical_cbcrs[]` are the top-level registration tables consumed by `cam_cc_sm8750_desc`.

The file’s significant differentiator is that every PLL uses Taycan ELU register/ops tables, so PLL configuration is more uniform than in the mixed-family SM8650 and X1E80100 variants.

## Control Flow
The runtime path is intentionally thin:

1. Static declarations define PLLs, post-dividers, parent maps, rate tables, root generators, branch clocks, GDSCs, resets, and registration arrays.
2. The file packages those declarations into `cam_cc_sm8750_driver_data` and `cam_cc_sm8750_desc`.
3. The platform driver matches `"qcom,sm8750-camcc"` from device tree.
4. `cam_cc_sm8750_probe()` calls `qcom_cc_probe(pdev, &cam_cc_sm8750_desc)`.
5. After probe, all meaningful activity flows through CCF callbacks. Consumer drivers request clock handles, set rates, enable or disable branches, assert or deassert resets, and attach to GDSCs; the common Qualcomm helpers perform the hardware register writes using the static metadata here.

Although the control flow is short, the static graph matters. The naming pattern shows that CAMNOC clocks fan out into OFE, TFE, IFE-lite, and IPE-related consumers, so correctness depends on the branch and source hierarchy being internally consistent.

## Dependencies
The source depends directly on:

- Core Linux frameworks for clocks, platform drivers, modules, and regmap.
- `dt-bindings/clock/qcom,sm8750-camcc.h` for exported clock/reset/GDSC IDs.
- Qualcomm helper headers `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.

The file also depends implicitly on the Qualcomm clock-controller common layer for:

- Taycan ELU PLL programming ops.
- `qcom_cc_probe()` registration behavior.
- RPM-aware operation, because the descriptor sets `.use_rpm = true`.

Without those helpers, this file is just a set of static tables and cannot interact with hardware on its own.

## Integration Points
Important integration points are:

- The device-tree compatible string `"qcom,sm8750-camcc"`.
- The dt-binding IDs from `qcom,sm8750-camcc.h`, which downstream camera/IP drivers use to request clocks, resets, and power domains.
- RPM-integrated Qualcomm clock management via `.use_rpm = true`.
- Four critical CBCRs covering driver AHB, driver XO, GDSC, and sleep clocks, which integrate the controller with boot and low-power policy.
- Board-supplied reference clocks (`bi_tcxo`, `bi_tcxo_ao`, `sleep_clk`) and internally generated PLL outputs that form the top of the camera clock tree.

This driver is the registration boundary between generic camera clients and SM8750-specific hardware details. Camera function drivers integrate through stable IDs and CCF APIs, while this file hides the register layout and mux topology.

## Risks
The main risks are structural rather than algorithmic:

- This file hardcodes all register offsets, reset offsets, GDSC offsets, and parent selections. A single mistaken constant can break a whole functional block while leaving probe superficially intact.
- The SM8750 topology includes multiple similar TFE and CAMNOC branches. Copy/paste mistakes are easy in that pattern, especially where several clocks share the same rate table but have different parents or enable registers.
- All PLLs are Taycan ELU based, which simplifies the family mix, but it also means a systematic misunderstanding of that PLL programming model would affect the entire controller.
- The file exports only static legal rates. If a camera client expects a rate not present in the associated `freq_tbl`, requests may fail or round unexpectedly.
- The power domain tree is shallow but critical. If OFE, TFE, or IPE GDSCs are sequenced incorrectly relative to Titan top, clock enables may appear correct while the hardware remains inaccessible.
- The clock ID array must stay aligned with the dt-binding header. Any mismatch can create cross-wiring between consumer requests and the wrong register block.

## Test/Build Signals
Visible test and build signals are limited:

- Kernel build is the first gate; the file references many IDs and helper symbols that must all resolve correctly.
- Successful module registration is implied by `module_platform_driver(cam_cc_sm8750_driver)` and the OF device table entry.
- Probe success depends on `qcom_cc_probe()` being able to register the regmap-backed clocks, resets, PLLs, and GDSCs described by `cam_cc_sm8750_desc`.
- Runtime validation would come from camera clients successfully enabling OFE/TFE/IPE/ICP clocks, programming supported rates, and controlling the associated GDSCs without timeout or bus faults.
- There are no unit tests, assertions, or schema-like validation passes in this file, so most defects would surface only through build failures, probe failures, or hardware bring-up regressions.

For this source, the strongest operational signals would be successful camera-subsystem bring-up on SM8750 hardware and stable suspend/resume behavior around the critical CBCR and GDSC paths.
