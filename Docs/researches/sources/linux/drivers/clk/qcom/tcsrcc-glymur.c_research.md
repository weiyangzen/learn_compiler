# Research: sources/linux/drivers/clk/qcom/tcsrcc-glymur.c

## Purpose
This file implements the Glymur TCSR clock-reference controller. It mainly exports enable gates for eDP, several PCIe ports, several USB2/USB3/USB4 instances, all sourced from a pad-level TCXO reference.

## Important APIs/data structures
- `struct clk_branch` instances for thirteen reference-enable clocks, including eDP, PCIe 1-4, USB2 1-4, USB3 0-1, and USB4 1-2.
- `static struct clk_regmap *tcsr_cc_glymur_clocks[]`: dt-binding-indexed clock table.
- `static const struct regmap_config tcsr_cc_glymur_regmap_config`: 32-bit MMIO register layout with `max_register = 0x94`.
- `static const struct qcom_cc_desc tcsr_cc_glymur_desc`: common descriptor for `qcom_cc_probe()`.

## Control flow
- All clock nodes are plain `clk_branch` gates with `BRANCH_HALT_DELAY` and a single parent index, `DT_BI_TCXO_PAD`.
- `tcsr_cc_glymur_probe()` directly invokes `qcom_cc_probe()` with the descriptor.
- Driver registration uses `subsys_initcall()` and an explicit unregister function in `module_exit()`.

## Dependencies
- Qualcomm common clock framework headers, including some broader headers like `clk-alpha-pll.h` and `gdsc.h` that are not materially used by the logic here.
- Device-tree clock IDs from `dt-bindings/clock/qcom,glymur-tcsr.h`.
- Platform-device and regmap support.

## Integration points
- Matches `compatible = "qcom,glymur-tcsr"`.
- Provides pad reference enables to PCIe, display, and USB subsystems on Glymur.
- Uses the generic Qualcomm CC probe path, so all registration and OF clock-provider wiring are delegated to common code.

## Risks
- The file includes more Qualcomm clock headers than it strictly uses, which slightly increases maintenance noise and can obscure how simple the implementation really is.
- As with other TCSR drivers, correctness is mostly in the offset table; a mistaken register offset would flip the wrong peripheral reference gate.
- The delayed halt check fits this hardware pattern, but if hardware semantics changed to a skip or voted halt mode, failures would only show at runtime.

## Test/build signals
- Build signal is successful alignment with `qcom,glymur-tcsr.h`.
- Runtime signal is consumer-visible registration of all thirteen reference-enable clocks.
- No explicit tests or probe-time special handling exist beyond the common CC path.
