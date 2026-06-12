# Research: sources/linux/drivers/clk/qcom/videocc-sm8450.c

## Purpose
This file provides VideoCC support for SM8450 and SM8475. It describes two PLLs, MVS0/MVS1 source and divider chains, resets, four nested GDSCs, and driver metadata for Qualcomm’s higher-level `qcom_cc_probe()` path.

## Important APIs/Data Structures
- `video_cc_pll0` and `video_cc_pll1` are the alpha PLL roots.
- Divider and branch clocks form the MVS0/MVS1 clock trees.
- GDSCs include companion domains and parent-linked main domains.
- `video_cc_sm8450_resets[]` exposes interface, block, and clock ARES resets.
- `video_cc_sm8450_driver_data` supplies alpha PLL arrays and critical CBCR lists.
- `video_cc_sm8450_desc` sets `use_rpm = true` and passes `driver_data`.

## Control Flow
Probe only performs variant selection. If the node is `qcom,sm8475-videocc`, it swaps both PLL register layouts to Lucid OLE and replaces the PLL configs. Registration and RPM-managed setup are then delegated to `qcom_cc_probe()`.

## Dependencies
It relies on Qualcomm CC core code that understands `struct qcom_cc_driver_data`, RPM-backed probing, PLL helpers, GDSC/reset support, and `dt-bindings/clock/qcom,sm8450-videocc.h`.

## Integration Points
The driver matches `qcom,sm8450-videocc` and `qcom,sm8475-videocc`. Critical CBCR metadata tells the shared probe path which clocks must stay enabled.

## Risks
Variant handling mutates global PLL descriptors before shared probe. A wrong compatible or incomplete variant update would silently program the wrong PLL register model.

## Test/Build Signals
Build signals are descriptor and driver-data correctness. Runtime signals are successful `qcom_cc_probe()`, correct RPM-backed access, and stable PLL/clock behavior on both SM8450 and SM8475.
