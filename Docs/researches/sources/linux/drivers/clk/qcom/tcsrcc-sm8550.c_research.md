# Research: sources/linux/drivers/clk/qcom/tcsrcc-sm8550.c

## Purpose
This driver provides TCSR reference-clock gates for SM8550-family hardware and a related SAR2130P variant. It exports PCIe, UFS, UFS pad, USB2, and USB3 reference enables from a shared TCSR register window.

## Important APIs/data structures
- `struct clk_branch` gates for `tcsr_pcie_0_clkref_en`, `tcsr_pcie_1_clkref_en`, `tcsr_ufs_clkref_en`, `tcsr_ufs_pad_clkref_en`, `tcsr_usb2_clkref_en`, and `tcsr_usb3_clkref_en`.
- `static struct clk_regmap *tcsr_cc_sar2130p_clocks[]`: reduced clock table for SAR2130P.
- `static struct clk_regmap *tcsr_cc_sm8550_clocks[]`: fuller SM8550 clock table including UFS-specific outputs.
- `static const struct qcom_cc_desc tcsr_cc_sar2130p_desc` and `tcsr_cc_sm8550_desc`: descriptors chosen via OF match data.
- `of_device_get_match_data()`, `qcom_cc_map()`, and `qcom_cc_really_probe()`: the probe-time flow.

## Control flow
- The file declares one regmap layout and two descriptors, one for `qcom,sar2130p-tcsr` and one for `qcom,sm8550-tcsr`.
- `tcsr_cc_sm8550_probe()` retrieves the descriptor from OF match data and passes it to `qcom_cc_map()` for register mapping.
- After mapping, probe unconditionally calls `qcom_cc_really_probe(&pdev->dev, &tcsr_cc_sm8550_desc, regmap)`.
- Driver registration is done via `subsys_initcall()` and explicit unregister on module exit.

## Dependencies
- Qualcomm common clock helpers and regmap/platform support.
- Device-tree binding IDs from `dt-bindings/clock/qcom,sm8550-tcsr.h`.
- OF match-data plumbing for the SoC variant split.

## Integration points
- Matches both `compatible = "qcom,sar2130p-tcsr"` and `compatible = "qcom,sm8550-tcsr"`.
- Publishes TCSR-based reference gates to PCIe, UFS, and USB consumers.
- Uses the descriptor supplied by match data for mapping, but then relies on a hard-coded descriptor for final registration.

## Risks
- The probe path appears inconsistent: `qcom_cc_map()` uses the match-data descriptor, but `qcom_cc_really_probe()` always registers `tcsr_cc_sm8550_desc`. For the SAR2130P compatible, that means mapping is variant-aware while final clock exposure is not. This looks like a real maintenance or functional risk.
- The driver uses `BRANCH_HALT_SKIP` rather than delayed halt checks, so it assumes these gates do not provide reliable halt feedback.
- Because both variants share one source file and one binding header, future divergence in clock count could amplify the descriptor-selection issue.

## Test/build signals
- Build signal is compilation against `qcom,sm8550-tcsr.h` and OF match data for two compatibles.
- Runtime validation should include probing both SM8550 and SAR2130P variants, specifically checking that SAR2130P does not expose the extra SM8550-only clocks unexpectedly.
- No explicit tests are included in the file.
