# Research: sources/linux/drivers/clk/qcom/gcc-sar2130p.c

## Purpose
This file implements the Qualcomm SAR2130P Global Clock Controller driver. It describes the SAR2130P GCC hardware as a collection of PLL roots, muxes, RCG clock sources, branch gates, resets, dynamic-frequency-scaling-capable serial clocks, and GDSC power domains, then registers that description through the shared Qualcomm clock-controller framework. Compared with larger automotive-style GCC drivers, this one concentrates on PCIe, USB3, QUPV3, display, video, GPU, DDRSS, PDM, SDCC, and several MMU/TBU vote domains.

## Important APIs/data structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv`: define `gcc_gpll0`, `gcc_gpll1`, `gcc_gpll4`, `gcc_gpll5`, `gcc_gpll7`, `gcc_gpll9`, plus post-divided outputs `gcc_gpll0_out_even` and `gcc_gpll9_out_even`.
- `struct parent_map` and `struct clk_parent_data`: map mux register values to parent clocks. Inputs combine `DT_BI_TCXO`, `DT_SLEEP_CLK`, PLL outputs, PCIe pipe clocks, and the USB3 PHY pipe clock provided from device tree.
- `struct clk_regmap_phy_mux`, `struct clk_regmap_mux`, `struct clk_rcg2`, `struct clk_branch`, and `struct clk_regmap_div`: represent the programmable clock tree for SAR2130P peripherals.
- `static struct clk_regmap *gcc_sar2130p_clocks[]`: the master exported clock table indexed by binding IDs.
- `static const struct qcom_reset_map gcc_sar2130p_resets[]`: reset and async-reset descriptions for display, GPU, PCIe, PHYs, PDM, QUPV3, SDCC, USB, video, IRIS, and DDRSS SPAD related blocks.
- `static const struct clk_rcg_dfs_data gcc_dfs_clocks[]`: DFS registration set for QUPV3 wrapper serial clock sources.
- `static struct gdsc *gcc_sar2130p_gdscs[]`: publishes both functional power domains and several votable MMU/TBU-related GDSCs.
- `static const struct regmap_config gcc_sar2130p_regmap_config` and `static const struct qcom_cc_desc gcc_sar2130p_desc`: package the hardware description for generic registration helpers.
- Probe-time helper APIs:
  - `qcom_cc_map()`
  - `qcom_cc_register_rcg_dfs()`
  - `qcom_branch_set_clk_en()`
  - `regmap_write()`
  - `qcom_cc_really_probe()`

## Control flow
Most of the file is declarative setup. `subsys_initcall(gcc_sar2130p_init)` registers the platform driver early in subsystem initialization. When the kernel matches a DT node with `qcom,sar2130p-gcc`, `gcc_sar2130p_probe()` executes.

Probe starts by mapping the GCC register space through `qcom_cc_map()`. It then registers DFS support for the listed QUPV3 serial clock sources. Before handing registration to the common framework, it forces several fabric-support clocks on: display AHB, video AHB/XO, and GPU configuration AHB. After that, probe performs a direct `regmap_write(regmap, 0x62204, 0x0)` to clear `GDSC_SLEEP_ENA_VOTE`. The in-file comment explains the intent: stop GDSC votes from being automatically removed during sleep. Only then does the driver call `qcom_cc_really_probe()` to expose the clock controller services to the rest of the kernel.

Like other Qualcomm GCC drivers, there is no complex runtime state machine in this file. Runtime behavior is delegated to the common clock, reset, and GDSC frameworks after registration.

## Dependencies
- Linux kernel framework headers:
  - `linux/clk-provider.h`
  - `linux/module.h`
  - `linux/of.h`
  - `linux/platform_device.h`
  - `linux/regmap.h`
- Qualcomm clock framework headers:
  - `clk-alpha-pll.h`
  - `clk-branch.h`
  - `clk-rcg.h`
  - `clk-regmap.h`
  - `clk-regmap-divider.h`
  - `clk-regmap-mux.h`
  - `clk-regmap-phy-mux.h`
  - `gdsc.h`
  - `reset.h`
- Shared Qualcomm clock-controller helper functions provided through the same driver subsystem
- Device-tree clock binding constants from `dt-bindings/clock/qcom,sar2130p-gcc.h`

The source depends heavily on the shared implementation of regmap-backed clocks and Qualcomm CC registration, with probe containing only the SAR2130P-specific setup steps.

## Integration points
- Device-tree match point: compatible string `qcom,sar2130p-gcc`.
- DT-provided parent clocks are part of the ABI. The top-level enum for DT clock inputs must remain synchronized with the binding definitions.
- Consumers acquire clocks by the IDs exported in `gcc_sar2130p_clocks[]`.
- Reset clients use `gcc_sar2130p_resets[]`.
- Power-domain consumers integrate through `gcc_sar2130p_gdscs[]`, including both PCIe/USB domains and the votable MMU/TBU support domains.
- DFS integration is limited to QUPV3 wrapper serial clock sources, enabling coordinated rate switching for those peripherals.
- PCIe and USB PHY pipe clocks are integrated as external parent sources through PHY-aware mux objects.

## Risks
- Clearing `GDSC_SLEEP_ENA_VOTE` is a low-level policy override with platform-specific power-management implications. If the register address or semantics differ across revisions, sleep or resume behavior can break subtly.
- The driver uses many hard-coded register offsets and direct reset definitions. Any mismatch with hardware documentation will surface as peripheral instability rather than clean compile-time errors.
- Always-on clock decisions in probe are required for display/video/GPU support, but they also embed assumptions about boot-time dependencies and acceptable idle-power cost.
- The votable MMU/TBU GDSCs broaden the integration surface beyond ordinary peripheral power domains; misdescribing their flags or addresses could affect memory-translation infrastructure rather than just device-local power.
- Parent-map errors are especially risky for PHY-fed clocks such as PCIe and USB pipe paths because failures may only appear when links train or high-speed I/O becomes active.

## Test/build signals
- Build signal: successful compilation requires the SAR2130P GCC DT binding header and the Qualcomm clock framework sources that provide the clock ops, CC helpers, reset support, and GDSC support.
- Probe success signal: `qcom_cc_map()`, DFS registration, the required register write, and `qcom_cc_really_probe()` all succeed.
- Functional signals implied by the source:
  - display/video/GPU support clocks remain enabled after probe
  - QUPV3 DFS-capable serial RCGs register
  - PCIe, USB3, SDCC, PDM, video, and related consumers can resolve clocks/resets/GDSCs by binding ID
  - sleep handling preserves GDSC votes according to the explicit `GDSC_SLEEP_ENA_VOTE` clear operation
- Failure signals:
  - probe returns an error on regmap setup or DFS registration failure
  - resume, PCIe link training, USB bring-up, or display/video path failures can indicate broken parent maps, reset offsets, or power-domain descriptions even when the GCC driver itself loads
