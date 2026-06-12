# Research: sources/linux/drivers/clk/qcom/gcc-qcs615.c

## Purpose
This driver defines the QCS615 Global Clock Controller. It registers the SoC clock tree, reset map, and power domains for subsystems centered on PCIe, UFS, USB2/USB3, EMAC, QUPV3 wrap0/wrap1, SDCC, QSPI, CE, GPU/display/video-facing bus clocks, and several MMU/TBU vote domains.

## Important APIs/Data Structures
- `struct clk_alpha_pll` instances (`gpll0`, `gpll3`, `gpll4`, `gpll6`, `gpll7`, `gpll8`) provide the core roots. `gpll6_out_main` and `gpll8_out_main` are real alpha PLL postdiv clocks, while `gpll0_out_aux2_div` and `gpll3_out_aux2_div` are modeled as `struct clk_fixed_factor` rather than hardware postdividers.
- `gcc_qcs615_hws[]` exports those two fixed-factor divider clocks separately as plain `clk_hw` entries. This is a structural distinction from the regmap-based clocks in `gcc_qcs615_clocks[]`.
- `struct clk_rcg2` roots cover CPU/AHB, EMAC, GP clocks, PCIe aux/refgen, PDM, QSPI, both QUPV3 wrappers, SDCC, UFS PHY internal clocks, USB secondary and primary sources, and a `vsensor` source.
- `struct clk_branch` definitions gate the consumer-visible outputs. The export table is broad and includes bus clocks, PHY support clocks, wrapper core clocks, clockrefs, and storage/networking clocks.
- `struct gdsc` models five concrete power domains (`emac`, `pcie_0`, `ufs_phy`, `usb20_sec`, `usb30_prim`) plus seven votable HLOS1 MMU/TBU domains. `gcc_qcs615_gdscs[]` is the registration array.
- `struct qcom_reset_map gcc_qcs615_resets[]` covers EMAC, QUSB2/USB PHYs, PCIe, UFS PHY, USB secondary/primary, and SDCC reset controls.
- `struct clk_rcg_dfs_data gcc_dfs_clocks[]` enables DFS registration for all twelve QUPV3 serial-engine roots across wrap0 and wrap1.
- `struct qcom_cc_desc gcc_qcs615_desc` ties together regmap settings, `clk_hw` exports, regmap clocks, resets, and GDSCs for the shared Qualcomm probe helper.

## Control Flow
Probe behavior here is more opinionated than in the other two drivers:
1. `gcc_qcs615_init()` registers the platform driver during `subsys_initcall`.
2. Matching on `"qcom,qcs615-gcc"` calls `gcc_qcs615_probe()`.
3. The probe maps the controller registers with `qcom_cc_map()`.
4. Before registering clocks, the probe forces two miscellaneous bits through `regmap_update_bits()` at `0x0b084` and `0x9b000` to disable the GPLL0 active input toward MM blocks and the GPU.
5. The probe then forces a set of always-on branch clocks with `qcom_branch_set_clk_en()`: camera AHB/XO, display AHB/XO, GPU config AHB, video AHB/XO, and `GCC_CPUSS_GNOC_CLK`.
6. DFS support is registered for all QUPV3 wrap0/wrap1 serial-engine RCGs with `qcom_cc_register_rcg_dfs()`.
7. `qcom_cc_really_probe()` publishes the descriptor.

The steady-state runtime path is otherwise table-driven through the common regmap clock and GDSC helpers.

## Dependencies
- Core kernel clock/regmap/platform interfaces plus Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT binding IDs from `dt-bindings/clock/qcom,qcs615-gcc.h`; the clock, reset, and GDSC arrays are indexed by those constants.
- External DT parents are limited to `bi_tcxo`, `bi_tcxo_ao`, and `sleep_clk`, with most topology built from internal GPLLs and fixed-factor derived roots.
- Regmap parameters are provided by `gcc_qcs615_regmap_config` (`32-bit` registers, stride `4`, max register `0xa609c`, fast I/O enabled).

## Integration Points
- Device tree compatibility: `"qcom,qcs615-gcc"`.
- QUPV3 integration is a major focus because both wrappers expose six serial-engine DFS-capable roots plus wrapper core and AHB clocks.
- Storage and I/O integration is broad: UFS PHY, PCIe, SDCC, USB2 secondary, USB3 primary, QSPI, and EMAC all consume clocks or power domains from this file.
- The fixed-factor `clk_hw` exports for `GPLL0_OUT_AUX2_DIV` and `GPLL3_OUT_AUX2_DIV` matter to consumers that expect those derived roots even though they are not regmap clocks.
- The always-on branch enables suggest the driver is responsible for baseline fabric visibility for camera, display, GPU config, video, and CPU GNOC paths before leaf consumers probe.

## Risks
- The probe contains hard-coded register writes outside the declarative clock tables. Those offsets are SoC-specific and easy to break during refactoring because they are not tied to symbolic reset or clock IDs.
- The always-on branch enables can mask missing consumer requests during casual testing while still being required for stable boot or multimedia bring-up.
- DFS is enabled for twelve serial-engine RCGs; any mismatch between DFS registration and the actual `clk_rcg2` definitions would affect runtime scaling behavior rather than probe-time correctness.
- Power-domain coverage includes several votable MMU/TBU GDSCs. Misconfiguration there could destabilize whole interconnect or memory-translation paths, not only one peripheral.

## Test/Build Signals
- The source follows the standard Qualcomm GCC registration pattern and should build cleanly when the matching platform support is enabled.
- The explicit `regmap_update_bits()` and `qcom_branch_set_clk_en()` calls are strong runtime signals that boot validation should verify register side effects, not just successful `qcom_cc_really_probe()`.
- Because the file exposes PCIe, UFS, USB, EMAC, and dual QUPV3 wrappers, meaningful runtime coverage should include at least one path from storage, networking, USB, and serial-engine clients.
- No build or runtime tests were executed as part of this research task.
