# Research: sources/linux/drivers/clk/qcom/camcc-kaanapali.c

## Purpose
This file is the main Kaanapali camera clock controller. It defines the PLL tree, programmable clock roots, branch clocks, resets, and power domains that feed the SoC camera subsystem, then registers everything through the Qualcomm common clock-controller framework.

## Important APIs/Data Structures
- Eight local alpha PLLs (`cam_cc_pll0` through `cam_cc_pll7`) and their post-dividers provide the high-frequency sources for the camera fabric.
- Multiple parent maps and `clk_parent_data` arrays describe how each root clock generator can select between TCXO and the available PLL outputs.
- RCGs such as `cam_cc_camnoc_rt_axi_clk_src`, `cam_cc_cci_*_clk_src`, `cam_cc_cre_clk_src`, `cam_cc_csid_clk_src`, `cam_cc_icp_*_clk_src`, `cam_cc_ife_lite*_clk_src`, `cam_cc_ipe_nps_clk_src`, `cam_cc_jpeg_clk_src`, `cam_cc_ofe_clk_src`, `cam_cc_qdss_debug_clk_src`, `cam_cc_tfe_*_clk_src`, and the AHB/XO sources define the programmable roots.
- Large `clk_branch` sets model downstream enables for CAMNOC, CCI, CRE, CSI timers, CSIPHY, ICP, IFE Lite, IPE, JPEG, OFE, TFE, and trace/debug paths.
- `cam_cc_kaanapali_gdscs[]` defines six power domains and `cam_cc_kaanapali_resets[]` defines the subsystem reset map.
- `cam_cc_kaanapali_desc` packages clocks, resets, GDSCs, critical CBCRs, and PLL driver data for `qcom_cc_probe()`.

## Control Flow
The file is almost entirely declarative. Probe simply calls `qcom_cc_probe(pdev, &cam_cc_kaanapali_desc)`. That descriptor causes the Qualcomm common clock framework to create the regmap, configure the eight local PLLs, register all clock IDs in `cam_cc_kaanapali_clocks[]`, register the reset controls, and expose the GDSC power domains. The functional structure is hierarchical: PLLs feed post-dividers, post-dividers feed RCGs, RCGs feed branch clocks, and the branch clocks sit inside power-domain and reset boundaries for major camera blocks.

## Dependencies
- Qualcomm common clock controller support from `common.h`.
- Qualcomm alpha PLL, post-divider, branch, RCG, regmap, GDSC, and reset helper code.
- DT binding IDs from `qcom,kaanapali-camcc.h`.
- Indexed DT parents for AHB, `bi_tcxo`, `bi_tcxo_ao`, and sleep clock.
- Built by `CONFIG_CLK_KAANAPALI_CAMCC`, which also builds the separate CAMBIST MCLK provider.

## Integration Points
- Exports the main camera clock namespace used by CAMNOC, CCI buses, CSIPHY timers, IFE Lite, IPE, JPEG, OFE, and TFE blocks.
- Registers reset lines and GDSCs for the same subsystem, so consumers can coordinate clocks, reset, and power from one provider.
- Uses `use_rpm = true`, indicating that this controller participates in the Qualcomm RPM-backed common clock flow.
- The paired CAMBIST controller source is built separately, so full camera bring-up spans more than one provider even under one Kconfig symbol.

## Risks
- The file is large and repetitive, so copy/paste maintenance mistakes are a real risk, especially across near-identical TFE, CCI, CSI timer, and PLL post-divider blocks.
- Frequency tables and parent maps are hardcoded in C; any silicon-bin or firmware-driven variation requires source updates rather than simple DT data changes.
- Power-domain, reset, and clock definitions are tightly coupled in one file, so an error in one table can break probe for the whole camera subsystem.
- Because many branches are marked only with `CLK_SET_RATE_PARENT` and not `CLK_IS_CRITICAL`, boot-time requirements depend heavily on consumer ordering and critical CBCR coverage.

## Test/Build Signals
- Built when `CONFIG_CLK_KAANAPALI_CAMCC` is enabled.
- Binds through `compatible = "qcom,kaanapali-camcc"` and uses the standard `qcom_cc_probe()` path.
- No test code is present; runtime validation is mainly successful registration of the large clock/reset/GDSC ID set and correct camera-subsystem bring-up.
