# Research: sources/linux/drivers/clk/qcom/gcc-msm8960.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the `qcom,gcc-msm8960` and `qcom,gcc-apq8064` device-tree compatibles. It describes the register-level clock tree, reset lines, board reference clocks, and probe/remove path needed to expose the SoC clock provider through the common Qualcomm clock-controller framework.

## Important APIs/data structures
- `struct clk_pll`, `struct clk_hfpll`, `struct clk_rcg`, and `struct clk_branch` are the primary per-clock building blocks. The file uses them to model PLLs, high-frequency CPU/L2 PLLs, root clock generators, and gate/branch clocks.
- Parent selection is encoded through `struct parent_map` plus `struct clk_parent_data` arrays such as `gcc_pxo_pll8`, `gcc_pxo_pll8_cxo`, and `gcc_pxo_pll8_pll3`. These map firmware clock names like `pxo` and `cxo` and internal PLL votes into mux selections.
- Rate programming is table-driven through `struct freq_tbl` arrays. Repeated peripheral families share common tables, for example GSBI UART/QUP, GP clocks, SDC, TSIF, and USB reference sources.
- `gcc_msm8960_clks[]` and `gcc_apq8064_clks[]` are the exported clock index tables keyed by the dt-binding IDs from `qcom,gcc-msm8960.h`. They are the handoff point to the common registration code.
- `gcc_msm8960_resets[]` and `gcc_apq8064_resets[]` are `struct qcom_reset_map` tables keyed by reset dt-binding IDs from `qcom,gcc-msm8960.h`.
- `gcc_msm8960_desc` and `gcc_apq8064_desc` are `struct qcom_cc_desc` descriptors that package the regmap config, clock tables, and reset tables for `qcom_cc_probe()`.

## Control flow
1. Static declarations build the clock topology up front: PLLs (`pll3`, `pll8`, `pll14`), vote clocks (`pll4_vote`, `pll8_vote`, `pll14_vote`), HFPLLs (`hfpll0`, `hfpll1`, `hfpll2`, `hfpll3`, `hfpll_l2`), many RCG sources, and matching branch clocks.
2. The file then assembles SoC-specific export tables. `msm8960` and `apq8064` share most definitions, but `apq8064` includes additional clocks such as SATA, PCIe, CE3, extra USB instances, and extra HFPLLs.
3. `gcc_msm8960_probe()` selects a `qcom_cc_desc` from `device_get_match_data()`, registers external board clocks with `qcom_cc_register_board_clk()` for `cxo` and `pxo`, and then calls `qcom_cc_probe()` to register the clock/reset provider.
4. After probe, `apq8064` swaps `hfpll1.d` and `hfpll_l2.d` to alternate `*_8064_data` register layouts, then either populates DT children with `devm_of_platform_populate()` or creates a fallback `qcom-tsens` platform device with `platform_device_register_data()`.
5. `gcc_msm8960_remove()` unregisters the fallback `tsens` child if one was created.

## Dependencies
- Linux driver infrastructure: `platform_driver`, `module`, `of`, `of_platform`, `regmap`, and reset-controller headers.
- Qualcomm clock framework headers: `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-hfpll.h`, and `reset.h`.
- DT binding enums from `dt-bindings/clock/qcom,gcc-msm8960.h` and `dt-bindings/reset/qcom,gcc-msm8960.h`.
- Common helper APIs used directly in probe/remove: `qcom_cc_register_board_clk()`, `qcom_cc_probe()`, `devm_of_platform_populate()`, `platform_device_register_data()`, and `platform_device_unregister()`.

## Integration points
- Device tree matching is through `gcc_msm8960_match_table[]` with compatibles `qcom,gcc-msm8960` and `qcom,gcc-apq8064`.
- Consumers reference clocks and resets by the dt-binding indices that correspond to the positions filled in `gcc_msm8960_clks[]`, `gcc_apq8064_clks[]`, `gcc_msm8960_resets[]`, and `gcc_apq8064_resets[]`.
- External oscillator inputs are not synthesized here; the driver requires board clock registration for `cxo` at 19.2 MHz and `pxo` at 27 MHz before the rest of the graph can resolve.
- Thermal-sensor integration is local to this driver: it either populates child nodes beneath the GCC node or instantiates a legacy `qcom-tsens` child platform device itself.

## Risks
- The file is dominated by large manually enumerated register tables. A single wrong register offset, halt bit, or reset bit can misclock or wedge a peripheral with little local validation.
- `gcc_msm8960_probe()` mutates `hfpll1.d` and `hfpll_l2.d` for `apq8064` only after `qcom_cc_probe()` has run. That sequencing relies on downstream HFPLL operations consulting the live `.d` pointer later rather than assuming the original layout at registration time.
- The `msm8960` and `apq8064` tables are similar but not identical. Cross-SoC copy/paste drift is a maintenance risk, especially around optional blocks like SATA, PCIe, USB variants, and extra HFPLLs.
- The fallback `qcom-tsens` registration path means GCC probing is coupled to a child thermal device. If child-node expectations change, clock probe can fail for reasons outside pure clock registration.

## Test/build signals
- Build-facing signals are the static `platform_driver` registration, `MODULE_DEVICE_TABLE(of, ...)`, and successful compilation against the Qualcomm clock framework and the `qcom,gcc-msm8960` dt-binding enums.
- Probe-time success depends on `qcom_cc_register_board_clk()` succeeding for both board oscillators and `qcom_cc_probe()` accepting the selected descriptor and regmap configuration (`max_register` `0x3660` for `msm8960`, `0x3880` for `apq8064`).
- The source contains no self-tests or assertions. Functional validation is primarily implicit: device-tree matching, consumer clock lookup by exported IDs, and runtime behavior of peripherals behind GSBI, SDC, USB, SATA, PCIe, CE, and RPM/PMIC branches.
