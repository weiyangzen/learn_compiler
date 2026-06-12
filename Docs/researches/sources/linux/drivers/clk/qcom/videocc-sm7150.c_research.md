# Research: sources/linux/drivers/clk/qcom/videocc-sm7150.c

## Purpose
This file provides the SM7150 VideoCC driver. It defines one PLL, IRIS and XO-derived sources, several video path branches, and three GDSCs covering Venus and the two vcodec domains.

## Important APIs/Data Structures
- `videocc_pll0` is the sole programmable PLL.
- `videocc_iris_clk_src` and `videocc_xo_clk_src` are the exported source generators.
- Branch clocks cover IRIS AHB, MVS0/MVS1 AXI and core, MVSC core/control AXI, and Venus AHB.
- `venus_gdsc`, `vcodec0_gdsc`, and `vcodec1_gdsc` include hardware-control and polling-related flags.
- `videocc_sm7150_desc` is the registration descriptor for the common Qualcomm clock code.

## Control Flow
Probe maps the register block, configures the Fabia PLL, force-enables the XO path with `qcom_branch_set_clk_en(regmap, 0x984)`, and registers everything through `qcom_cc_really_probe()`.

## Dependencies
The file uses Qualcomm CCF helpers, PLL/RCG/branch/GDSC building blocks, and `dt-bindings/clock/qcom,sm7150-videocc.h`.

## Integration Points
It binds to `qcom,sm7150-videocc`. DT consumers request exported clock IDs; video power control uses the GDSCs defined here. The driver is delivered as a loadable platform module.

## Risks
The driver hardcodes the XO always-on register and GDSC coupling registers, so wrong offsets would produce subtle bring-up failures. It also assumes a single SoC layout without runtime variant branching.

## Test/Build Signals
Build success requires matching Qualcomm headers and DT bindings. Runtime confidence comes from successful probe, working XO retention, and correct enable/power sequencing for Venus and vcodec clients.
