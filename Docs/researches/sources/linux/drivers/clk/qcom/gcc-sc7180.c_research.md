# Research: sources/linux/drivers/clk/qcom/gcc-sc7180.c

## Purpose
This file implements the Global Clock Controller driver for the Qualcomm SC7180 SoC. It defines the GCC register-backed clock graph, reset mappings, and GDSC power domains for SC7180, then registers them using the common Qualcomm clock-controller framework. Relative to the newer SA8775P and SAR2130P drivers, this file also exposes one standalone `clk_hw` fixed-factor output in addition to the regmap-backed clocks, reflecting a slightly different descriptor layout.

## Important APIs/data structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv`: define root PLLs `gpll0`, `gpll1`, `gpll4`, `gpll6`, and `gpll7`, plus `gpll0_out_even`.
- `struct clk_fixed_factor gcc_pll0_main_div_cdiv`: exports a fixed divide-by-2 derivative of `gpll0` and is published through the descriptor’s `clk_hws` path rather than the regmap-backed clock array.
- `struct parent_map` and `struct clk_parent_data`: describe source-selection inputs including `bi_tcxo`, `bi_tcxo_ao`, `sleep_clk`, and several GPLL outputs.
- `struct clk_rcg2` and `struct clk_branch`: form the bulk of the SC7180 clock tree across CPU, camera, display, CE, NPU, QSPI, QUPV3, SDCC, UFS, USB, video, modem-support, and low-speed peripheral domains.
- `static struct gdsc *gcc_sc7180_gdscs[]`: registers UFS PHY, USB30 primary, and two votable MMNOC MMU TBU GDSCs.
- `static struct clk_hw *gcc_sc7180_hws[]`: publishes the fixed-factor hardware clock `GCC_GPLL0_MAIN_DIV_CDIV`.
- `static struct clk_regmap *gcc_sc7180_clocks[]`: publishes the rest of the GCC clock outputs and sources.
- `static const struct qcom_reset_map gcc_sc7180_resets[]`: defines reset lines for QUSB2 PHYs, UFS PHY, USB30, USB3 PHY/DP PHY blocks, and the USB PHY configuration AHB2PHY block.
- `static struct clk_rcg_dfs_data gcc_dfs_clocks[]`: DFS registration set for QUPV3 serial clock sources.
- `static const struct regmap_config gcc_sc7180_regmap_config` and `static const struct qcom_cc_desc gcc_sc7180_desc`: package all exported objects for common-framework registration.
- Probe uses:
  - `qcom_cc_map()`
  - `regmap_update_bits()`
  - `qcom_branch_set_clk_en()`
  - `qcom_cc_register_rcg_dfs()`
  - `qcom_cc_really_probe()`

## Control flow
The driver registers via `core_initcall(gcc_sc7180_init)`. Once the kernel matches a DT node with `qcom,gcc-sc7180`, `gcc_sc7180_probe()` runs.

Probe maps the GCC register block with `qcom_cc_map()`. Before registering clocks, it disables the GPLL0 active input to selected multimedia, NPU, and GPU blocks by setting bits through three `regmap_update_bits()` calls on miscellaneous registers. The in-file comment identifies those consumers explicitly: MM blocks, NPU, and GPU. The driver then forces several clocks to remain enabled, including CPU system interconnect, video AHB/XO, camera AHB/XO, display AHB/XO, and GPU configuration AHB clocks.

After those hardware-conditioning steps, probe registers DFS support for the QUPV3 serial clock sources and finally calls `qcom_cc_really_probe()` to publish clocks, resets, and GDSCs. From that point on, standard kernel clock/reset/power-domain consumers interact with the controller through the common frameworks.

## Dependencies
- Linux kernel headers:
  - `linux/clk-provider.h`
  - `linux/err.h`
  - `linux/kernel.h`
  - `linux/module.h`
  - `linux/of.h`
  - `linux/platform_device.h`
  - `linux/regmap.h`
- Qualcomm clock framework headers:
  - `clk-alpha-pll.h`
  - `clk-branch.h`
  - `clk-rcg.h`
  - `clk-regmap.h`
  - `common.h`
  - `gdsc.h`
  - `reset.h`
- Device-tree binding constants from `dt-bindings/clock/qcom,gcc-sc7180.h`

The driver depends on the common Qualcomm clock controller infrastructure for nearly all runtime operations, with this file supplying SoC-specific topology and probe-time register conditioning.

## Integration points
- Device-tree match point: compatible string `qcom,gcc-sc7180`.
- Clock consumers use binding IDs exported through both `gcc_sc7180_clocks[]` and `gcc_sc7180_hws[]`. The split matters because `GCC_GPLL0_MAIN_DIV_CDIV` is not a regmap-backed clock entry.
- Reset consumers integrate through `gcc_sc7180_resets[]`.
- Power-domain consumers integrate through `gcc_sc7180_gdscs[]`, especially the UFS PHY, USB30 primary, and votable MMNOC MMU TBU domains.
- DFS integration covers the QUPV3 wrapper serial clock sources.
- Parent clocks rely on firmware names such as `bi_tcxo`, `bi_tcxo_ao`, and `sleep_clk`, so DT or firmware naming must stay aligned with the driver’s parent-data declarations.

## Risks
- The three `regmap_update_bits()` calls that disable GPLL0 active inputs are platform-specific hardware workarounds or policy settings. If the target registers or bit meanings change, multimedia, NPU, or GPU clocking can malfunction in non-obvious ways.
- The descriptor mixes `clk_hw` and `clk_regmap` exports. Consumers or maintenance changes that assume only one export style could miss `GCC_GPLL0_MAIN_DIV_CDIV`.
- Hard-coded offsets for resets and always-on branches make the driver sensitive to SoC documentation accuracy and derivative-chip differences.
- The use of firmware-name parent references means integration depends not only on local enums but also on externally supplied clock names. Name drift can break parent resolution at runtime.
- Votable GDSCs for MMNOC MMU TBU domains extend the impact radius of mistakes into shared memory-system infrastructure.

## Test/build signals
- Build signal: the file should compile when SC7180 GCC support, the DT binding header, and the Qualcomm clock-controller framework pieces are present.
- Probe success signal: regmap mapping works, the three `regmap_update_bits()` operations succeed, DFS registration succeeds, and `qcom_cc_really_probe()` returns success.
- Functional signals implied by the source:
  - selected MM/NPU/GPU GPLL0 active-input paths are disabled as intended during probe
  - CPU/video/camera/display/GPU support clocks remain enabled after probe
  - QUPV3 DFS-capable serial clocks register
  - fixed-factor `GCC_GPLL0_MAIN_DIV_CDIV` is exported alongside the regmap-backed GCC clocks
  - UFS PHY, USB30, and MMNOC TBU domains are available through GDSC registration
- Failure signals:
  - early probe failure on regmap or DFS registration problems
  - runtime consumer failures in UFS, USB, multimedia, NPU, or QUPV3 paths can indicate incorrect parent mappings, register-conditioning writes, or reset/GDSC definitions
