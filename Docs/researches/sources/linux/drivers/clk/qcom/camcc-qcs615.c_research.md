# Research: sources/linux/drivers/clk/qcom/camcc-qcs615.c

## Purpose
This file implements the Qualcomm camera clock controller for QCS615. It defines the clock-generation hierarchy for the Titan camera subsystem, the reset map for camera sub-blocks, and five GDSCs that describe the top-level and per-engine power domains used by BPS, IFE, and IPE hardware.

## Important APIs and Data Structures
- Four alpha PLL definitions (`cam_cc_pll0` through `cam_cc_pll3`) provide the main frequency sources. The file uses both Spark/default-style PLLs and a Brammo PLL with an exposed `aux2` post-divider output.
- `parent_map` and `clk_parent_data` arrays encode which PLL outputs can feed each root clock generator. Several functional groups reuse the same maps, showing that the clock tree is built from a small number of repeated parent-selection patterns.
- `struct clk_rcg2` objects plus frequency tables describe programmable sources for BPS, CCI, CPHY RX, CSI phy timers, fast/slow AHB, ICP, IFE, IPE, JPEG, LRME, and sensor MCLK clocks.
- `struct clk_branch` entries expose gated leaf clocks for all major camera engines. The branch definitions use halt checks heavily to model when hardware should be considered quiescent after disable.
- GDSCs are modeled explicitly as `titan_top_gdsc`, `bps_gdsc`, `ife_0_gdsc`, `ife_1_gdsc`, and `ipe_0_gdsc`. Each child domain points at `titan_top_gdsc` as its parent, and `ipe_0_gdsc` additionally enables FF retention.
- `cam_cc_qcs615_clocks[]`, `cam_cc_qcs615_resets[]`, `cam_cc_qcs615_gdscs[]`, and `cam_cc_qcs615_plls[]` are the exported tables consumed by the shared framework.
- `qcom_cc_desc cam_cc_qcs615_desc` is the single registration descriptor. Unlike the newer SA8775P and SC7180 drivers, it does not perform a custom pre-probe PLL configuration sequence.

## Control Flow
- The file constructs the QCS615 camera clock tree declaratively: PLLs first, then parent maps and RCG frequency plans, then branch clocks, then GDSCs and reset tables.
- `cam_cc_qcs615_clocks[]` maps every public binding ID to a clock provider instance. The array includes both root generators and leaf branches so consumers can request either programmable or final clocks depending on the DT contract.
- `cam_cc_qcs615_probe()` simply calls `qcom_cc_probe(pdev, &cam_cc_qcs615_desc)`. All actual mapping, registration, reset-controller setup, and GDSC publication are delegated to the common Qualcomm clock code.
- Platform binding is controlled by the `"qcom,qcs615-camcc"` compatible string.

## Dependencies
- It depends on Linux clock-provider infrastructure and Qualcomm helper layers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, and `reset.h`.
- The binding contract comes from `<dt-bindings/clock/qcom,qcs615-camcc.h>`.
- All registration flows through the Qualcomm common clock framework and its `qcom_cc_probe()` helper.
- External firmware or DT must provide the `bi_tcxo` parent root referenced through the `DT_BI_TCXO` index.

## Integration Points
- The camera subsystem integrates through exported clocks for BPS, ICP, IFE0/1, IFE Lite, IPE0, LRME, JPEG, CAMNOC AXI, and CSI PHY timers.
- Sensor-facing integration is represented by `cam_cc_mclk0..3_clk_src` and their branch clocks, which let sensor drivers request camera master clock outputs.
- Power-domain integration is stronger here than in Milos: each major compute block has its own GDSC under Titan top, allowing downstream consumers or genpd-aware drivers to coordinate power with clock enables.
- Reset integration is explicit for BPS, CAMNOC, CCI, CPAS, CSI PHY, ICP, IFE, IFE Lite, IPE, JPEG, LRME, MCLK, and Titan top blocks.

## Risks
- The file relies on many reused frequency tables and parent maps. That keeps the source compact, but it also means one mistaken parent relationship can affect multiple hardware blocks at once.
- Branch-only clocks such as some AXI or AHB gates omit explicit parents in their definitions, so the correctness of their surrounding topology depends on external hardware assumptions and framework expectations.
- No explicit runtime-PM or PLL pre-programming step is present. This is simpler, but it means the driver assumes the generic probe path and reset/default hardware state are sufficient for bring-up.
- The long resource arrays must stay aligned with the QCS615 binding header. Any mismatch would export the wrong clock under a valid DT index.

## Test/Build Signals
- Build success requires the QCS615 binding header and Qualcomm clock framework APIs to match the resource tables and PLL ops used here.
- Probe success is observed through successful `qcom_cc_probe()` registration for `"qcom,qcs615-camcc"`.
- Runtime correctness should show up as working clock rate changes for BPS/IFE/IPE/JPEG/LRME paths, usable sensor MCLK outputs, and proper hierarchical power-domain behavior across Titan top and child GDSCs.
