# Research: sources/linux/drivers/clk/qcom/gcc-msm8974.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the `qcom,gcc-msm8974` family and also carries variant handling for `qcom,gcc-msm8226` and `qcom,gcc-msm8974pro*`. It declares the GCC clock tree, reset map, and a small power-domain set so the common Qualcomm clock-controller core can publish clocks, resets, and GDSCs to device-tree consumers.

## Important APIs/data structures
- Core clock objects are built from `struct clk_pll`, `struct clk_regmap`, `struct clk_rcg2`, and `struct clk_branch`. Compared with the msm8960 driver, this file leans heavily on `clk_rcg2` plus table-driven branch clocks.
- Parent muxing is represented by `struct parent_map` and `struct clk_parent_data` arrays such as `gcc_xo_gpll0` and `gcc_xo_gpll0_gpll4`, allowing sources to select the external XO, `gpll0`, and for Pro variants `gpll4`.
- Frequency programming is encoded in many `struct freq_tbl` arrays for USB 3.0, BLSP QUP/UART, CE, GP, SDCC, TSIF, PDM, and USB HSIC/UTMI sources.
- `gcc_msm8226_clocks[]` and `gcc_msm8974_clocks[]` are the exported clock tables keyed by the dt-binding IDs from `qcom,gcc-msm8974.h`. The msm8974 table includes placeholder `NULL` entries that are filled only for Pro variants.
- `gcc_msm8226_resets[]` and `gcc_msm8974_resets[]` provide `struct qcom_reset_map` data; msm8974 exposes a much broader block-reset surface including NoC, USB, BLSP, CE, and subsystem restart controls.
- `usb_hs_hsic_gdsc` is the sole `struct gdsc` power domain exported by both SoC descriptors.
- `gcc_msm8226_desc` and `gcc_msm8974_desc` are the `struct qcom_cc_desc` packages consumed by `qcom_cc_probe()`.

## Control flow
1. Static initialization defines PLLs (`gpll0`, `gpll1`, `gpll4`), their vote clocks, parent maps, source RCGs, branch clocks, reset tables, and the USB HS/HSIC GDSC.
2. Two descriptor families are assembled: a smaller `msm8226` set and a larger `msm8974` set. The larger table also reserves slots for Pro-only clocks such as `gpll4` and SDCC1 calibration clocks.
3. `gcc_msm8974_probe()` checks the matched compatible. If the node is not plain `qcom,gcc-msm8974`, it applies one of two in-place overrides:
   - `msm8226_clock_override()` swaps a few frequency tables for CE1 and GP clocks.
   - `msm8974_pro_clock_override()` widens SDCC1 parent selection to include `gpll4`, swaps in a Pro-specific SDCC1 frequency table, and fills previously `NULL` exported clock slots for `gpll4` and SDCC1 calibration outputs.
4. Probe then registers the external XO board clock at 19.2 MHz through `qcom_cc_register_board_clk()`, registers the standard sleep clock through `qcom_cc_register_sleep_clk()`, and finally calls `qcom_cc_probe()`.
5. Module init/exit register and unregister the `platform_driver`.

## Dependencies
- Linux kernel subsystems: `platform_driver`, `module`, `of`, `clk-provider`, `regmap`, and reset-controller support.
- Qualcomm clock framework headers: `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- DT-binding enums from `dt-bindings/clock/qcom,gcc-msm8974.h` and `dt-bindings/reset/qcom,gcc-msm8974.h`.
- Probe relies on common helpers `qcom_cc_register_board_clk()`, `qcom_cc_register_sleep_clk()`, and `qcom_cc_probe()`.

## Integration points
- OF matching is through `gcc_msm8974_match_table[]` with compatibles `qcom,gcc-msm8226`, `qcom,gcc-msm8974`, `qcom,gcc-msm8974pro`, and `qcom,gcc-msm8974pro-ac`.
- Consumers bind to the exported clock/reset IDs from the dt-binding headers, which index into the descriptor tables defined here.
- The driver expects an external `xo` board clock and a standard sleep clock to be present in the common Qualcomm clock topology.
- The only power-domain export from this file is `usb_hs_hsic_gdsc`, so USB HS/HSIC consumers integrate through both clocks and that single GDSC.
- Variant support is partly implemented by mutating global clock-source data and export-table entries at probe time rather than by fully separate per-SoC source files.

## Risks
- `gcc_msm8974_probe()` always calls `qcom_cc_probe(pdev, &gcc_msm8974_desc)` even when the matched data is `&gcc_msm8226_desc`. That makes the dedicated `gcc_msm8226_desc` effectively unused in probe and creates a clear risk that msm8226 registration depends on partial overrides rather than its own descriptor tables.
- Variant handling mutates shared global structures in place, including frequency tables, parent lists, and exported clock slots. That is compact, but it makes probe-order assumptions and increases the chance of subtle cross-variant coupling.
- The file uses a very large set of static register definitions and branch gates. As with other Qualcomm GCC drivers, one incorrect bitfield or register offset can silently break a peripheral domain.
- Pro-only functionality is represented by `NULL` placeholders in `gcc_msm8974_clocks[]` until override code fills them. Any future consumer or helper that assumes those slots are always valid would be fragile.

## Test/build signals
- Build signals are the successful compilation of the large static clock/reset tables, `MODULE_DEVICE_TABLE(of, ...)`, and linkage against the Qualcomm clock core and GDSC support.
- Probe-time success requires the XO board clock registration, sleep clock registration, and `qcom_cc_probe()` regmap setup against `max_register` `0x1fc0`.
- The source has no local tests. Runtime validation is indirect: BLSP, SDCC, CE, USB2/USB3, TSIF, NoC, LPASS, MSS, and restart/reset consumers must resolve their IDs and behave correctly after registration.
