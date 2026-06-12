# Research: sources/linux/drivers/clk/qcom/tcsrcc-sm8650.c

## Purpose
This driver exposes SM8650-family TCSR reference-clock gates and contains a special compatibility path for Milos. The main outputs are PCIe, UFS, UFS pad, USB2, and USB3 reference enables.

## Important APIs/data structures
- `struct clk_branch` gates for the six reference-enable clocks.
- `static struct clk_regmap *tcsr_cc_sm8650_clocks[]`: the shared clock table used for both compatibles.
- `static const struct qcom_cc_desc tcsr_cc_sm8650_desc`: descriptor passed to the common probe path.
- `of_device_is_compatible()`: probe-time branch used to mutate the clock table for the Milos variant.

## Control flow
- Static declarations define the six gates and the common descriptor.
- `tcsr_cc_sm8650_probe()` checks whether the node is compatible with `"qcom,milos-tcsr"`.
- For Milos, probe rewrites the UFS gate’s `halt_reg` and `enable_reg` from `0x31110` to `0x31118` and nulls out the USB2 and USB3 clock table entries.
- Probe then calls `qcom_cc_probe()` with the mutated descriptor state.
- Registration uses `subsys_initcall()` and a manual unregister function.

## Dependencies
- Qualcomm branch/regmap/common clock infrastructure.
- Device-tree binding IDs from `dt-bindings/clock/qcom,sm8650-tcsr.h`.
- OF-compatible matching against both `qcom,milos-tcsr` and `qcom,sm8650-tcsr`.

## Integration points
- Matches both SM8650 and Milos TCSR nodes.
- Supplies reference gates to PCIe, storage, and USB consumers.
- Reuses one static clock table for both variants by mutating the objects before registration.

## Risks
- Probe mutates static global clock objects and the shared clock table in place. If multiple instances or reprobes ever occur, state can leak across devices.
- For the Milos variant, USB2 and USB3 table entries are set to `NULL`, which is simple but means consumers must precisely match the reduced binding contract.
- The UFS gate is repointed onto what is otherwise the USB2 register slot, so this variant-specific remap deserves careful review whenever register definitions change.

## Test/build signals
- Build signal is successful compilation with the shared SM8650 binding IDs.
- Runtime validation should include both compatibles, with special attention to the Milos variant exposing no USB2/USB3 clocks and using the remapped UFS register.
- No self-tests are present.
