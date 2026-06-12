# Research: sources/linux/drivers/clk/qcom/tcsrcc-kaanapali.c

## Purpose
This file provides the Kaanapali TCSR reference-clock controller, exporting a small set of gate clocks for PCIe, UFS, USB2, and USB3 reference distribution.

## Important APIs/data structures
- `struct clk_branch` objects for `tcsr_pcie_0_clkref_en`, `tcsr_usb3_clkref_en`, `tcsr_ufs_clkref_en`, and `tcsr_usb2_clkref_en`.
- `static struct clk_regmap *tcsr_cc_kaanapali_clocks[]`: clock lookup table keyed by dt-binding IDs.
- `static const struct regmap_config tcsr_cc_kaanapali_regmap_config`: MMIO geometry for the TCSR window.
- `static const struct qcom_cc_desc tcsr_cc_kaanapali_desc`: descriptor passed to the generic Qualcomm CC registration path.

## Control flow
- The file defines four simple branch gates with `BRANCH_HALT_DELAY`.
- Three gates carry `DT_BI_TCXO_PAD` as their parent source; the PCIe 0 gate lacks explicit parent metadata and behaves like a pure enable bit in this source.
- Probe is a direct `qcom_cc_probe(pdev, &tcsr_cc_kaanapali_desc)`.
- The driver is registered through `subsys_initcall()` with a matching unregister path in `module_exit()`.

## Dependencies
- Qualcomm branch/regmap/common clock headers.
- Device-tree IDs from `dt-bindings/clock/qcom,sm8750-tcsr.h`, even though the compatible string is Kaanapali-specific.
- Platform-driver and regmap support.

## Integration points
- Matches `compatible = "qcom,kaanapali-tcsr"`.
- Supplies the reference-enable clocks consumed by PCIe, UFS, and USB PHY-side drivers.
- Depends on the generic CC probe to publish the OF clock provider.

## Risks
- The inclusion of the SM8750 binding header in a Kaanapali source means array semantics are inherited from that binding; if the SoCs diverge later, this reuse can become a source of subtle mismatch.
- `tcsr_pcie_0_clkref_en` lacks explicit parent metadata while the other gates specify the pad clock, so clock-tree introspection is less informative for that one output.
- The file is declarative and small, so offset mistakes are the dominant functional risk.

## Test/build signals
- Build signal is successful compilation against the reused `qcom,sm8750-tcsr.h` binding IDs.
- Runtime signal is that four clkref gates register and can be requested by peripheral consumers.
- No internal tests or custom probe-time validation exist.
