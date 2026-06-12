# Research: sources/linux/drivers/clk/qcom/gcc-sc8180x.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the SC8180x SoC. It describes the GCC clock topology, reset map, and GDSCs for a larger peripheral set than SC7280, then delegates registration to the shared Qualcomm clock-controller framework for the device-tree compatible `qcom,gcc-sc8180x`.

## Important APIs/data structures
- `struct clk_alpha_pll` plus `struct clk_alpha_pll_postdiv` define GPLL roots such as `gpll0`, `gpll1`, `gpll4`, `gpll7`, and `gpll9`, using Trion PLL support and the `trion_vco` range table.
- `struct parent_map` and `struct clk_parent_data` arrays describe mux relationships among `bi_tcxo`, `sleep_clk`, audio reference input, and multiple GPLL outputs including named external parents like `gpll2` and `gpll5`.
- `struct freq_tbl` tables and `struct clk_rcg2` instances supply programmable source clocks for EMAC, GP timers, NPU, PCIe aux/refgen, PDM, QSPI, QUPV3 wrappers, SDCC, TSIF, multiple UFS controllers, and multiple USB controllers.
- `struct clk_branch` instances gate the bus, functional, hw-controlled, and pipe clocks. Some use `clk_branch_simple_ops`, which signals hardware-controlled clock paths distinct from ordinary branch gating.
- `struct gdsc` objects model many GCC-managed power domains: EMAC, four PCIe controllers, two UFS card domains, UFS PHY, three USB30 domains, and MMNOC/Turing vote domains.
- `struct qcom_reset_map gcc_sc8180x_resets[]` exposes the reset controller mapping for the SoC-specific reset IDs.
- `struct clk_rcg_dfs_data gcc_sc8180x_dfs_clocks[]` registers DFS support for QUPV3 wrap0, wrap1, and wrap2 serial engine source clocks.
- `static const u32 gcc_sc8180x_critical_cbcrs[]` identifies CBCR registers that must remain enabled as critical clocks.
- `struct qcom_cc_driver_data gcc_sc8180x_driver_data` packages critical CBCRs, DFS RCGs, and a custom register-configuration callback.
- `struct qcom_cc_desc gcc_sc8180x_desc` combines the regmap, clock table, resets, GDSCs, RPM usage flag, and driver data for common probe logic.

## Control flow
Like other Qualcomm GCC drivers, most of the file is declarative. Runtime behavior is concentrated in shared probe helpers plus a small SoC-specific configuration callback:

1. The static declarations build the clock tree and export arrays of clocks, resets, GDSCs, DFS RCGs, and critical CBCRs.
2. `gcc_sc8180x_probe()` calls `qcom_cc_probe(pdev, &gcc_sc8180x_desc)`.
3. Through `gcc_sc8180x_desc.driver_data`, the common probe path can consume:
   - `gcc_sc8180x_critical_cbcrs` to keep selected camera/display/video/CPU/NPU/GPU clocks active.
   - `gcc_sc8180x_dfs_clocks` to register DFS on supported QUPV3 sources.
   - `clk_sc8180x_regs_configure()` to program MISC registers disabling the GPLL0 active input path for NPU and GPU (`regmap_update_bits()` on `0x4d110` and `0x71028`).
4. `gcc_sc8180x_desc.use_rpm = true` signals integration with RPM-managed resources during the shared Qualcomm registration flow.

Initialization uses `core_initcall(gcc_sc8180x_init)`, slightly earlier than a normal module init, reflecting the need for core clock infrastructure during device bring-up.

## Dependencies
- Linux kernel support from `bitops`, `clk-provider`, `platform_device`, `regmap`, `reset-controller`, OF, and module infrastructure.
- Device-tree identifiers from `dt-bindings/clock/qcom,gcc-sc8180x.h`.
- Local Qualcomm clock-controller components from `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `gdsc.h`, and `reset.h`.
- Shared Qualcomm helper flow through `qcom_cc_probe()` and the `qcom_cc_driver_data` callback/data contract.

## Integration points
- Device tree matches through `.compatible = "qcom,gcc-sc8180x"`.
- Peripheral drivers integrate by requesting exported clocks from `gcc_sc8180x_clocks`, resets from `gcc_sc8180x_resets`, and power domains from `gcc_sc8180x_gdscs`.
- RPM participation is explicit via `.use_rpm = true`, so this driver is not only a local register-block provider but also part of RPM-coordinated clock/power sequencing.
- DFS registration covers QUPV3 wrappers 0, 1, and 2, expanding serial-engine integration relative to smaller SoC variants.
- The driver exposes several hardware-controlled UFS clock branches (`*_hw_ctl_clk`), which indicates integration with storage hardware blocks that can autonomously manage portions of the clocking path.

## Risks
- The file mixes ordinary branch clocks with hardware-controlled branches and RPM-aware behavior; mistakes in classification could produce subtle runtime faults rather than immediate probe failures.
- Critical clock handling is delegated through `gcc_sc8180x_driver_data`, so changes to the descriptor or shared probe contract can accidentally drop always-on requirements.
- The custom MISC register writes for NPU/GPU alter active input selection policy; incorrect values here can destabilize accelerator or GPU clocking in ways not obvious from the declarative clock tree.
- Large peripheral coverage increases mismatch risk between dt-binding IDs and the populated arrays, especially for PCIe, UFS, and USB variants.
- Because `use_rpm` is enabled, failures may depend on interactions outside this file’s local register definitions.

## Test/build signals
- Build signal: this file depends on Qualcomm common clock support including `qcom_cc_probe()` with `driver_data` handling, Trion PLL ops, and GDSC/reset infrastructure.
- Binding signal: probe succeeds only when the platform device matches `qcom,gcc-sc8180x` and the GCC register range supports the declared `max_register`.
- Runtime signal: successful registration implicitly requires the shared probe path to process critical CBCRs, DFS RCGs, GDSCs, resets, and RPM integration without error.
- Policy signal: the register configuration callback makes NPU/GPU MISC programming part of successful bring-up, not optional tuning.
- Functional signal: the presence of multiple UFS, USB, PCIe, and EMAC domains suggests validation should at minimum exercise clock exposure across those families, because the file is a broad SoC-wide provider rather than a single-subsystem driver.
