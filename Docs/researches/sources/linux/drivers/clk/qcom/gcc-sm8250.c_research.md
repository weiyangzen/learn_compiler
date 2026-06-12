# Research: sources/linux/drivers/clk/qcom/gcc-sm8250.c

## Purpose
This file implements the Qualcomm SM8250 Global Clock Controller driver. Like the SM8150 variant, it describes the SoC’s GCC-owned clocks, reset lines, and power domains for registration by the shared Qualcomm clock framework. It covers major blocks including PCIe, UFS, USB3, QUPv3, SDCC, TSIF, GPU, NPU, display, camera, and video, but it also reflects SM8250-specific topology changes such as an additional `gpll4`, a third PCIe controller, read-only post-dividers, more votable GDSCs, and a small set of clocks forced on at probe time.

## Important APIs And Data Structures
- `struct clk_alpha_pll` definitions for `gpll0`, `gpll4`, and `gpll9`, plus `struct clk_alpha_pll_postdiv gpll0_out_even`, establish the primary PLL roots. SM8250 uses the Lucid PLL type and `clk_alpha_pll_fixed_lucid_ops`.
- Shared mux metadata lives in `gcc_parent_map_*` and `gcc_parent_data_*` arrays. The file includes both normal and always-on parent descriptors, such as `gcc_parent_data_0_ao` using `"bi_tcxo_ao"` for the CPU subsystem AHB source.
- `struct freq_tbl` tables define rate plans for RCGs. Reused tables drive groups of similar clocks, especially the QUPv3 serial engines.
- `struct clk_rcg2` models programmable sources, while `struct clk_regmap_div` introduces read-only divider stages for `gcc_cpuss_ahb_postdiv_clk_src` and the USB mock-UTMI post-dividers.
- `struct clk_branch` models downstream gates. The file uses multiple halt behaviors such as `BRANCH_HALT`, `BRANCH_HALT_VOTED`, and branch-only enables with upstream parents plus `CLK_SET_RATE_PARENT`.
- `struct gdsc` instances describe PCIe, UFS, USB, and four votable MMNOC MMU TBU power domains. Several SM8250 GDSCs use `PWRSTS_RET_ON`, reflecting retention-capable domains.
- `struct qcom_reset_map gcc_sm8250_resets[]` provides a larger reset surface than SM8150, including separate PCIe link-down and PHY companion resets and timed deassertion metadata for video AXI resets.
- `struct clk_regmap *gcc_sm8250_clocks[]` is the public binding table from dt-binding clock IDs to the local clock objects.
- `struct qcom_cc_desc gcc_sm8250_desc` aggregates the regmap configuration and all exported resource arrays for the probe helpers.
- Probe uses `qcom_cc_map`, `regmap_update_bits`, `qcom_branch_set_clk_en`, `qcom_cc_register_rcg_dfs`, and `qcom_cc_really_probe`.

## Control Flow
The operational path is again centered in probe:
1. `subsys_initcall` registers `gcc_sm8250_driver`.
2. A device tree node with compatible `"qcom,gcc-sm8250"` triggers `gcc_sm8250_probe`.
3. Probe maps the controller registers with `qcom_cc_map`.
4. Probe clears the active `GPLL0` input path for NPU and GPU through writes to MISC registers at `0x4d110` and `0x71028`.
5. Probe force-enables a set of always-on infrastructure clocks via `qcom_branch_set_clk_en`, including video/camera/display AHB paths, CPU DVM, GPU config AHB, and system NoC to CPU subsystem AHB.
6. Probe registers DFS-enabled QUPv3 serial-engine RCGs through `qcom_cc_register_rcg_dfs`.
7. Probe completes registration through `qcom_cc_really_probe`, publishing the descriptor contents to the kernel clock, reset, and power-domain subsystems.

The declarative control structure repeats throughout the file:
- Define PLL parents and mux metadata.
- Define frequency tables and source RCGs.
- Insert optional read-only post-dividers when hardware exposes an intermediate divider stage.
- Define branch gates consuming those sources.
- Export all pieces through indexed arrays for clock IDs, reset IDs, and GDSC IDs.

## Dependencies
- Linux kernel subsystems: clock provider, regmap, platform bus, module support, and device tree support.
- Qualcomm clock framework headers local to `drivers/clk/qcom`: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree binding constants from `dt-bindings/clock/qcom,gcc-sm8250.h`.
- Shared Qualcomm clock-controller support for descriptor mapping, DFS registration, branch force-enable helpers, and final probe registration.

## Integration Points
- Device tree entry point is the `"qcom,gcc-sm8250"` compatible string.
- All downstream consumers obtain GCC clocks through the binding IDs exported in `gcc_sm8250_clocks[]`.
- Reset consumers integrate through `gcc_sm8250_resets[]`, which notably separates more PCIe-related reset domains than the SM8150 file.
- Power-domain users can attach to the registered GDSCs, including the extra votable MMNOC MMU TBU domains.
- QUPv3 serial-engine clocks are integrated with DFS registration through `gcc_dfs_clocks[]`, enabling runtime frequency-switch support for serial engines.
- The probe-time `qcom_branch_set_clk_en` calls create an implicit contract with other subsystems: some infrastructure clocks are expected to remain enabled regardless of direct consumer reference counting.
- CPU and USB paths integrate an extra divider stage through `clk_regmap_div_ro_ops`, meaning consumers see a logical clock node even when the divider is not software-programmable from this driver.

## Risks
- The driver is dominated by parallel tables and designated-index exports, so the highest maintenance risk is binding drift: if `qcom,gcc-sm8250.h` changes without synchronized array updates, consumers may request the wrong clock or reset.
- Probe now force-enables several clocks unconditionally. That is usually required for platform stability, but it can hide missing consumer dependencies and may complicate power analysis or low-power debugging.
- DFS registration is fatal here: unlike the SM8150 file, a failure from `qcom_cc_register_rcg_dfs` returns immediately. That gives stronger correctness guarantees but makes probe more brittle if DFS support regresses.
- Read-only divider nodes (`clk_regmap_div_ro_ops`) mirror hardware state rather than program it. If firmware or bootloader programming differs from kernel assumptions, rate reporting can diverge from intended topology without obvious local writes in this driver.
- Multiple PCIe instances and companion reset lines increase copy/paste risk across nearly identical definitions, especially where only register offsets differ.
- Votable GDSCs for MMNOC MMU TBUs add another integration surface: incorrect power-state assumptions by consumers or descriptor mistakes could affect shared multimedia memory translations.
- Some clocks referenced in probe-time always-on writes, such as `GCC_CAMERA_AHB_CLK`, `GCC_DISP_AHB_CLK`, `GCC_CPUSS_DVM_BUS_CLK`, and `GCC_SYS_NOC_CPUSS_AHB_CLK`, are forced by raw register offset rather than by named local clock objects in the probe function, which makes future auditing less self-documenting.

## Test/Build Signals
- Build signal: the file is a standard Linux platform driver module with Qualcomm GCC descriptor patterns, so successful compilation depends on the presence of the associated dt-binding constants and the Qualcomm clock framework helpers.
- Structural signal: `gcc_sm8250_clocks[]`, `gcc_sm8250_resets[]`, and `gcc_sm8250_gdscs[]` use designated indexes extensively; compiler errors or warnings here are a direct sign of binding mismatches.
- Runtime signal: driver probe requires successful regmap mapping and successful DFS registration; unlike SM8150, DFS failure aborts probe entirely.
- Runtime signal: probe explicitly enables a small set of infrastructure clocks, so bring-up validation should verify those branches remain asserted and that dependent camera/display/video/GPU/CPU interconnect clients no longer require ad hoc early boot enables elsewhere.
- Runtime signal: presence of read-only divider nodes and multiple retention-capable GDSCs suggests rate inspection and power-domain behavior should be checked during platform validation, especially for CPU AHB, USB mock-UTMI, and the extra PCIe/MMNOC-related domains.
