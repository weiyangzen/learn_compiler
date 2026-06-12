# Research: sources/linux/drivers/clk/qcom/gcc-sc7280.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the SC7280 SoC. It models the GCC clock tree as Linux Common Clock Framework objects, publishes reset lines and power domains, and binds the whole register block to the device tree compatible `qcom,gcc-sc7280`.

## Important APIs/data structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define the root GPLL clock sources such as `gcc_gpll0`, `gcc_gpll10`, `gcc_gpll4`, and `gcc_gpll9`, with Lucid PLL ops (`clk_alpha_pll_fixed_lucid_ops`, `clk_alpha_pll_postdiv_lucid_ops`).
- `struct parent_map` and `struct clk_parent_data` arrays encode mux selections between `bi_tcxo`, `sleep_clk`, internal GPLL outputs, PCIe pipe clocks, UFS symbol clocks, USB pipe clocks, and the MSS divider source.
- `struct freq_tbl` tables and `struct clk_rcg2` instances describe programmable root clock generators for GP timers, PCIe aux/rechange clocks, QUPV3 serial engines, SDCC, UFS, USB, QSPI, and security control clocks.
- `struct clk_branch` instances expose gateable leaf and bus clocks, typically using `clk_branch2_ops` or `clk_branch2_aon_ops`.
- `struct gdsc` entries model GCC-managed power domains for PCIe, UFS PHY, USB30, and MMU/TBU vote domains.
- `struct qcom_reset_map gcc_sc7280_resets[]` maps device-tree reset IDs to block reset control register offsets.
- `struct clk_rcg_dfs_data gcc_dfs_clocks[]` enumerates the QUPV3 serial engine RCGs that support dynamic frequency scaling registration.
- `struct qcom_cc_desc gcc_sc7280_desc` is the main descriptor handed to the common Qualcomm clock framework, combining regmap config, clocks, resets, and GDSCs.

## Control flow
The file is mostly declarative: it builds a static graph of PLLs, muxes, dividers, RCGs, branches, resets, and GDSCs. At runtime, `gcc_sc7280_probe()` performs the actual bring-up sequence:

1. `qcom_cc_map()` maps the GCC register block using `gcc_sc7280_regmap_config`.
2. Several camera, display, video, and GPU configuration clocks are forced on with `qcom_branch_set_clk_en()` and a direct `regmap_update_bits()` call, indicating boot-critical always-on requirements.
3. `qcom_branch_set_force_mem_core()` is applied to `gcc_ufs_phy_ice_core_clk` so the UFS PHY ICE core keeps memory/core resources forced on.
4. `qcom_cc_register_rcg_dfs()` registers DFS support for the QUPV3 wrap0/wrap1 serial engine source clocks.
5. `qcom_cc_really_probe()` registers the clock provider, reset controller, and GDSCs with the kernel clock/power frameworks.

Driver registration happens through a `platform_driver` matched on `gcc_sc7280_match_table`, with `subsys_initcall(gcc_sc7280_init)` causing early init suitable for foundational clock infrastructure.

## Dependencies
- Linux framework headers: `clk-provider`, `platform_device`, `regmap`, `module`, and OF support.
- Device-tree clock ID contract from `dt-bindings/clock/qcom,gcc-sc7280.h`.
- Qualcomm clock framework helpers from local headers: `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `clk-regmap-phy-mux.h`, `gdsc.h`, and `reset.h`.
- Probe-time behavior depends on common Qualcomm helpers such as `qcom_cc_map()`, `qcom_cc_register_rcg_dfs()`, `qcom_cc_really_probe()`, `qcom_branch_set_clk_en()`, and `qcom_branch_set_force_mem_core()`.

## Integration points
- Device tree integration is explicit through `.compatible = "qcom,gcc-sc7280"` and the exported clock/reset IDs in the SC7280 dt-binding header.
- Downstream peripherals consume clocks from the exported `gcc_sc7280_clocks` array and resets from `gcc_sc7280_resets`.
- Power domain users integrate through the `gcc_sc7280_gdscs` table, especially PCIe, UFS PHY, USB30, and MMU/TBU-related blocks.
- DFS-aware consumers of QUPV3 serial engines rely on the registered DFS RCG set in `gcc_dfs_clocks`.
- The probe’s always-on clock enables indicate hidden integration constraints with camera/display/video/GPU blocks that expect specific CBCRs to stay active independent of consumer reference counting.

## Risks
- The file is very register-offset heavy; incorrect offsets, parent maps, or frequency tables can silently mis-clock peripherals.
- The always-on register programming in probe bypasses consumer-driven enable logic, so refactoring without preserving those policy writes could break boot or runtime stability.
- UFS memory/core force-on handling is special-cased for `gcc_ufs_phy_ice_core_clk`; regressions here may appear as storage instability rather than obvious clock registration failure.
- DFS coverage is limited to listed QUPV3 RCGs. Missing or inconsistent DFS registration would affect serial engine rate changes instead of probe success.
- The breadth of static clock declarations makes enumeration drift against `qcom,gcc-sc7280.h` a maintenance risk.

## Test/build signals
- Build signal: the file must compile as a Linux Qualcomm clock driver with all referenced local clock framework types and ops available.
- Binding signal: successful probe requires a platform device with compatible `qcom,gcc-sc7280` and a valid register resource map.
- Runtime signal: `qcom_cc_map()`, DFS registration, and `qcom_cc_really_probe()` all return status codes that gate success.
- Functional signal: camera/display/video/GPU always-on branch programming and UFS ICE force-mem-core configuration are explicit runtime invariants visible in probe.
- Coverage signal: the file includes clocks, resets, and GDSCs together, so practical validation would need clock provider registration plus at least smoke checks for reset and power-domain exposure.
