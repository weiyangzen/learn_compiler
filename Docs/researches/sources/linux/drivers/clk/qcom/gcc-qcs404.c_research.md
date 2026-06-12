# Research: sources/linux/drivers/clk/qcom/gcc-qcs404.c

## Purpose
This file implements the Qualcomm Global Clock Controller for the QCS404 SoC. It registers clock roots, branch gates, resets, and a small set of power domains for a mixed peripheral set that includes BLSP serial blocks, MDSS/display, Oxili GPU, USB2/USB3, PCIe, Ethernet MAC, crypto, CDSP/WDSP support clocks, and SDCC.

## Important APIs/Data Structures
- `struct clk_alpha_pll` is used for several global PLLs (`gpll0_sleep_clk_src`, `gpll0_out_main`, `gpll0_ao_out_main`, `gpll1_out_main`, `gpll3_out_main`, `gpll4_out_main`). `gpll3_out_main` is paired with a local `alpha_pll_config` and `pll_vco` table, while `gpll0_ao_out_main` is marked critical and uses fixed ops.
- `struct clk_pll gpll6` plus `struct clk_regmap gpll6_out_aux` show that QCS404 mixes alpha PLL and classic PLL implementations in the same GCC driver.
- `struct clk_fixed_factor cxo` is exported through `gcc_qcs404_hws[]`; this is a notable difference from the other files because it registers a standalone hardware clock, not only regmap clocks.
- `struct clk_rcg2` instances provide the programmable source layer for APSS AHB, BLSP QUP/UART, display byte/esc/mdp/pclk/vsync, Ethernet, GP clocks, PDM, SDCC, USB, PCIe, and CDSP BIMC clocks.
- `struct clk_branch` instances implement consumer-visible gates. `gcc_qcs404_clocks[]` is the central export table and includes both sources and gates.
- `struct gdsc mdss_gdsc` and `oxili_gdsc` model the two power domains exposed by this file.
- `struct qcom_reset_map gcc_qcs404_resets[]` captures USB, PCIe, EMAC, GENI IR, and DSP restart/reset lines, including bit-based shared reset registers such as `GCC_PCIE_0_*_ARES`.
- `struct qcom_cc_desc gcc_qcs404_desc` collects the regmap config, the regmap clocks, the extra `clk_hw` array, resets, and GDSCs for the common Qualcomm probe path.

## Control Flow
The operational flow is compact:
1. `gcc_qcs404_init()` registers the platform driver at `core_initcall` time, slightly earlier than the `subsys_initcall` used by the other two files.
2. Matching on `"qcom,gcc-qcs404"` dispatches the device into `gcc_qcs404_probe()`.
3. `gcc_qcs404_probe()` maps the hardware with `qcom_cc_map()`.
4. The probe explicitly configures only `gpll3_out_main` using `clk_alpha_pll_configure()` and the local `gpll3_config`.
5. `qcom_cc_really_probe()` registers the descriptor contents and exposes the clocks, resets, and GDSCs to the kernel.

After probe, control is table-driven. The common Qualcomm regmap clock operations use the parent maps, parent-data arrays, and branch/RCG definitions declared in this source to resolve rate and enable requests.

## Dependencies
- Linux CCF/regmap/platform infrastructure plus Qualcomm helper layers from `clk-alpha-pll.h`, `clk-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT binding constants from `dt-bindings/clock/qcom,gcc-qcs404.h`.
- Device-tree supplied external parents referenced by index/name, including `"xo-board"`, `"sleep_clk"`, `"pcie_0_pipe_clk"`, DSI PHY PLL outputs, and the HDMI PHY PLL clock.
- Regmap setup from `gcc_qcs404_regmap_config` with `32-bit` access, stride `4`, max register `0x7f000`, and fast I/O enabled.

## Integration Points
- Device tree compatibility string: `"qcom,gcc-qcs404"`.
- Display integration is unusually rich for this file because several parents come from DSI0 PHY and HDMI PHY clock providers rather than only internal GPLLs.
- PCIe and USB integrations rely on both clock exports and shared reset bits, so consumers often depend on this file for more than clk-only registration.
- `gcc_qcs404_hws[]` exposes `cxo` as an extra hardware clock outside the regmap clock array, which means common-clock consumers may depend on both descriptor vectors.
- GDSC integration is limited to MDSS and Oxili, matching the display/GPU emphasis of the power-domain coverage.

## Risks
- The parent topology is heterogeneous: internal GPLLs, external PHY clocks, board XO, and sleep clock all appear in different parent maps. A wrong parent-map selector would cause subtle frequency or muxing errors rather than obvious probe failure.
- The file mixes alpha PLL, legacy PLL, fixed-factor, RCG, and branch clock types. Changes need to preserve the correct ops structure for each class.
- Several resets share a register with per-bit semantics (`0x3e040` for PCIe ARES lines and `0x0000c` for USB PHY-related resets). Incorrect bit positions would affect unrelated reset lines.
- `gpll0_ao_out_main` is marked `CLK_IS_CRITICAL`, so edits around that root can have system-wide consequences.

## Test/Build Signals
- The file follows standard kernel module conventions and should compile as a normal Qualcomm GCC driver with the matching Kconfig/DT support.
- The lack of DFS tables in this driver contrasts with the other two files; runtime validation should focus on clock parent/rate correctness and reset behavior rather than DFS registration.
- The presence of external display and PCIe pipe parents means integration testing should include provider ordering and DT completeness, not just standalone compilation.
- No build or runtime tests were executed as part of this research task.
