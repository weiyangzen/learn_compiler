# Research: sources/linux/drivers/clk/qcom/cambistmclkcc-kaanapali.c

## Purpose
This driver provides the separate camera BIST/master-clock controller for Kaanapali. It defines one local PLL, eight programmable MCLK sources, eight corresponding branch clocks, and marks the sleep clock path as critical.

## Important APIs/Data Structures
- `cam_bist_mclk_cc_pll0` is a Rivian EKO T alpha PLL configured for 960 MHz.
- `ftbl_cam_bist_mclk_cc_mclk0_clk_src[]` is the shared frequency table reused by all eight MCLK root generators.
- `cam_bist_mclk_cc_mclk0_clk_src` through `cam_bist_mclk_cc_mclk7_clk_src` are `clk_rcg2` roots with `hw_clk_ctrl = true`.
- `cam_bist_mclk_cc_mclk0_clk` through `cam_bist_mclk_cc_mclk7_clk` are the downstream `clk_branch` outputs.
- `cam_bist_mclk_cc_kaanapali_clocks[]`, `cam_bist_mclk_cc_kaanapali_plls[]`, and `cam_bist_mclk_cc_kaanapali_desc` package the controller for `qcom_cc_probe()`.

## Control Flow
The implementation is data-driven. Probe just calls `qcom_cc_probe()` with the Kaanapali CAMBIST descriptor. The descriptor supplies the regmap config, exported clock list, local PLL list, and one critical CBCR address for the sleep clock. Each MCLK source can select the external TCXO or the PLL main/even outputs, and each branch simply enables one corresponding source with rate propagation enabled.

## Dependencies
- Qualcomm common clock controller framework and alpha PLL/branch/RCG helpers.
- DT binding IDs from `qcom,kaanapali-cambistmclkcc.h`.
- DT parents identified as AHB clock, `bi_tcxo`, `bi_tcxo_ao`, and sleep clock by index.
- Built as part of `CONFIG_CLK_KAANAPALI_CAMCC`.

## Integration Points
- Built together with `camcc-kaanapali.c` from the same Kconfig symbol, but implemented as a separate clock provider.
- Exports dedicated camera master clocks that camera sensors or BIST logic can consume independently of the main CAMCC block.
- Uses `use_rpm = true`, indicating integration with the Qualcomm RPM-managed clock-control environment.

## Risks
- The file includes several helper headers (`clk-pll.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `gdsc.h`, `reset.h`) that are not visibly used in the local definitions, which suggests either template carryover or future-proofed includes.
- All eight MCLK roots reuse one frequency table, so any lane-specific electrical limitation would require structural changes rather than per-clock tuning.
- Only the sleep clock CBCR is marked critical; if other branches are required for boot-time camera firmware, that requirement is not encoded here.

## Test/Build Signals
- Built when `CONFIG_CLK_KAANAPALI_CAMCC` is enabled, alongside `camcc-kaanapali.o`.
- Follows the standard `qcom_cc_probe()` registration pattern with a dedicated OF compatible `qcom,kaanapali-cambistmclkcc`.
- No tests are included; correct build/probe plus visible registration of the MCLK clock IDs are the main signals.
