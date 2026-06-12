# Research: sources/linux/drivers/clk/qcom/tcsrcc-eliza.c

## Purpose
This driver exposes a small TCSR clock-controller block for Eliza, primarily reference-clock enables for HDMI, PCIe, UFS, and USB PHY-facing pads.

## Important APIs/data structures
- `struct clk_branch` instances for `tcsr_hdmi_clkref_en`, `tcsr_pcie_0_clkref_en`, `tcsr_pcie_1_clkref_en`, `tcsr_ufs_clkref_en`, `tcsr_usb2_clkref_en`, and `tcsr_usb3_clkref_en`.
- `static struct clk_regmap *tcsr_cc_eliza_clocks[]`: maps dt-binding IDs to those branch clocks.
- `static const struct regmap_config tcsr_cc_eliza_regmap_config`: simple 32-bit MMIO layout with a small `max_register`.
- `static const struct qcom_cc_desc tcsr_cc_eliza_desc`: descriptor consumed by the common Qualcomm CC probe.

## Control flow
- The file declares one parent slot, `DT_BI_TCXO_PAD`, and uses it as the source for the exported clock-reference gates.
- Each clock is a branch gate with `BRANCH_HALT_DELAY`, reflecting that the hardware needs a delayed halt check rather than immediate status sampling.
- `tcsr_cc_eliza_probe()` just calls `qcom_cc_probe(pdev, &tcsr_cc_eliza_desc)`.
- Registration uses explicit `subsys_initcall()` plus a matching `module_exit()` unregister path rather than `module_platform_driver()`.

## Dependencies
- Qualcomm common clock helpers from `clk-branch.h`, `clk-regmap.h`, and `common.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,eliza-tcsr.h`.
- Standard platform-device and regmap infrastructure.

## Integration points
- Matches `compatible = "qcom,eliza-tcsr"`.
- Exports reference-enable clocks typically consumed by peripheral PHY, PCIe, HDMI, and storage drivers.
- Assumes the firmware provides the `bi_tcxo_pad` parent as a DT clock input by index.

## Risks
- The file is simple, so the primary risk is array/index mismatch with the dt-binding header.
- Because all clocks are fixed gates over a shared pad clock, incorrect consumers or unintended always-on use can leak reference clocks to peripherals that should be off.
- Using `subsys_initcall()` means load order is slightly earlier than a plain module-platform-driver path; that matters if consumers assume the provider is available during subsystem initialization.

## Test/build signals
- Build-time signal is alignment with `qcom,eliza-tcsr.h`.
- Runtime validation is successful probe and the presence of the six clkref gate clocks to consumers.
- No explicit tests are provided in the file.
