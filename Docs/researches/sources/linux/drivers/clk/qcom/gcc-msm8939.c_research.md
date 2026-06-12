# Research: sources/linux/drivers/clk/qcom/gcc-msm8939.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the MSM8939 platform. It describes the SoC's root PLLs, rate-configurable generators, branch gates, reset lines, and GDSC power domains, then exposes them through the common Qualcomm clock-controller registration path. The file is effectively the hardware description layer that binds the `qcom,gcc-msm8939` device-tree node to Linux clock, reset, and power-domain frameworks.

## Important APIs/data structures
- `struct clk_pll` instances `gpll0` through `gpll6` and `bimc_pll` define the primary PLL register blocks. Several of them are paired with `struct clk_regmap` vote clocks such as `gpll0_vote` and `gpll6_vote`, which let downstream clocks reference shared PLL enables through vote bits in register `0x45000`.
- `struct pll_config` objects `gpll3_config` and `gpll4_config` hold the only explicit runtime PLL programming in this file. They are applied in probe through `clk_pll_configure_sr_hpm_lp(...)`.
- Parent-selection metadata is split between `struct parent_map` arrays and `struct clk_parent_data` arrays. Those tables encode mux values for sources such as XO, sleep clock, external audio clocks, DSI PHY clocks, and voted PLL outputs.
- `struct clk_rcg2` objects implement rate generators for major functional domains: BLSP serial engines, camera, display, SDCC, USB, GPU, multimedia, interconnect, and audio-related clocks. These generators usually reference `struct freq_tbl` tables built with the `F(...)` macro to map a target rate to a parent and divider/MND tuple.
- Branch clocks are registered as `struct clk_branch`/`struct clk_regmap` entries and collected in `gcc_msm8939_clocks[]`. The array is the exported clock inventory indexed by the dt-binding IDs from `qcom,gcc-msm8939.h`.
- `struct gdsc` objects such as `venus_gdsc`, `mdss_gdsc`, `jpeg_gdsc`, `vfe_gdsc`, `oxili_gdsc`, and per-core Venus domains describe power switch registers that the common Qualcomm GDSC code registers as generic power domains.
- `struct qcom_reset_map gcc_msm8939_resets[]` maps reset IDs from `qcom,gcc-msm8939.h` to individual block control register offsets.
- `struct qcom_cc_desc gcc_msm8939_desc` is the integration descriptor consumed by `qcom_cc_map()` and `qcom_cc_really_probe()`. It ties together the regmap configuration, clocks, resets, and GDSCs.

## Control flow
- File initialization is handled by `core_initcall(gcc_msm8939_init)`, which registers `gcc_msm8939_driver` as a platform driver early during boot, and `module_exit(gcc_msm8939_exit)` unregisters it on module removal.
- Device matching is simple: `gcc_msm8939_match_table[]` contains a single compatible string, `qcom,gcc-msm8939`.
- When a matching platform device appears, `gcc_msm8939_probe()` runs:
  1. `qcom_cc_map(pdev, &gcc_msm8939_desc)` creates the regmap for the GCC MMIO region.
  2. If mapping fails, probe returns the `PTR_ERR`.
  3. The driver explicitly programs two PLLs, `gpll3` and `gpll4`, with `clk_pll_configure_sr_hpm_lp(...)`.
  4. `qcom_cc_really_probe(&pdev->dev, &gcc_msm8939_desc, regmap)` registers every clock, reset, and GDSC described in `gcc_msm8939_desc`.
- Outside probe, the rest of the file is declarative. Parent maps feed RCGs, RCGs feed branch clocks, branch clocks populate `gcc_msm8939_clocks[]`, and the descriptor exposes that full topology to the common registration helper.

## Dependencies
- Linux framework headers: `clk-provider.h`, `regmap.h`, `reset-controller.h`, `platform_device.h`, `module.h`, and OF support headers.
- Qualcomm clock framework headers local to `drivers/clk/qcom`: `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- Device-tree binding headers:
  - `dt-bindings/clock/qcom,gcc-msm8939.h` for clock IDs used by `gcc_msm8939_clocks[]`.
  - `dt-bindings/reset/qcom,gcc-msm8939.h` for reset IDs used by `gcc_msm8939_resets[]`.
- Common Qualcomm helpers used directly in probe and registration: `qcom_cc_map`, `qcom_cc_really_probe`, and `clk_pll_configure_sr_hpm_lp`.

## Integration points
- The driver publishes clocks to client drivers via the GCC provider created by `qcom_cc_really_probe()`. The clock IDs referenced by consumers must align with the ordering in `gcc_msm8939_clocks[]`.
- Reset consumers integrate through the reset-controller registration backed by `gcc_msm8939_resets[]`.
- Multimedia and GPU power domains integrate through the GDSC framework using `gcc_msm8939_gdscs[]`, covering Venus, MDSS, JPEG, VFE, Oxili, and split Venus core domains.
- External clock names in parent tables such as `sleep_clk`, `dsi0pll`, `dsi0pllbyte`, `ext_pri_i2s`, `ext_sec_i2s`, and `ext_mclk` are integration contracts with other providers. If those firmware names are absent or renamed in device tree, affected muxes cannot resolve their parent relationships correctly.
- The driver also exposes interconnect-related clocks such as BIMC, PCNOC, system NOC, and TBU/TCU support clocks, so bus, SMMU, display, camera, GPU, Venus, and audio subsystems can coordinate through a single GCC block.

## Risks
- The file is large and table-heavy, so index mismatches between dt-binding IDs and `gcc_msm8939_clocks[]`/`gcc_msm8939_resets[]` would silently connect consumers to the wrong hardware clock or reset.
- Probe has explicit side effects only for `gpll3` and `gpll4`. If later hardware revisions require more PLL initialization but the file remains unchanged, registration may succeed while downstream rates are unstable.
- Several clocks depend on external parents named through firmware strings rather than local `clk_hw` pointers. Integration failures with DSI or external audio sources will surface only when a consumer tries to set or enable those clocks.
- GDSC definitions rely on hard-coded `gdscr` offsets and simple `PWRSTS_OFF_ON` state models. If power-domain sequencing needs extra flags or wait-state handling, this description may be incomplete even though registration succeeds.
- Some rate tables include fractional divider encodings and parent selections across multiple PLL families. Incorrect table entries would not be caught by type checking and could yield subtle rate errors for serial, multimedia, or GPU clients.

## Test/build signals
- Build signal: the file is a normal platform clock driver with `MODULE_DESCRIPTION`/`MODULE_LICENSE` and should compile when the corresponding Qualcomm clock driver configuration is enabled alongside the local helper headers it includes.
- Registration signal: successful runtime bring-up requires `qcom_cc_map()` and `qcom_cc_really_probe()` to complete without error for the `qcom,gcc-msm8939` compatible.
- Probe-time signal: `clk_pll_configure_sr_hpm_lp()` must succeed implicitly for `gpll3` and `gpll4`; there is no extra fallback path or diagnostic handling in this file.
- Consumer signal: the breadth of `gcc_msm8939_clocks[]`, `gcc_msm8939_resets[]`, and `gcc_msm8939_gdscs[]` indicates that display, camera, USB, SDCC, crypto, GPU, Venus, and audio subsystems are expected to be the main integration tests for this driver.
