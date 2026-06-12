# Research: sources/linux/drivers/clk/qcom/dispcc-milos.c

## Purpose
This driver defines the display clock controller for the Qualcomm Milos platform. It provides one DISP_CC PLL, the MDSS/DSI/DP clock branches sourced from that PLL or external PHY clocks, the display reset map, and two display GDSCs so the generic Qualcomm clock framework can register the controller for `qcom,milos-dispcc`.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` plus `disp_cc_pll0_config` define a single Lucid OLE PLL fed by `bi_tcxo`.
- Parent maps/data arrays capture selectable inputs from TCXO, sleep clock, GCC display GPLL0, the DSI0 PHY outputs, and the DP0 PHY link/VCO-div outputs.
- `struct clk_rcg2` objects implement the source clocks for AHB, byte, DPTX aux/link/pixel, ESC, MDP, pclk, rot, vsync, sleep, and XO roots.
- `struct clk_regmap_div` objects provide byte and DP link dividers, including read-only observation of link dividers where hardware owns the division.
- `struct clk_branch` objects expose the consumer-visible gates, including RSCC AHB/VSYNC and a non-GDSC AHB path.
- `struct gdsc disp_cc_mdss_core_gdsc` and `disp_cc_mdss_core_int2_gdsc` define two power domains with `POLL_CFG_GDSCR`, `RETAIN_FF_ENABLE`, and `HW_CTRL_TRIGGER`.
- `disp_cc_milos_clk_regs_configure()` writes `DISP_CC_MISC_CMD` bit `0x10` to enable MDP clock gating.
- `struct qcom_cc_driver_data` carries the PLL list, critical CBCR list (`SLEEP_CLK`, `XO_CLK`), and the custom register hook.
- `struct qcom_cc_desc disp_cc_milos_desc` aggregates all registration data and enables `use_rpm`.

## Control flow
The source sets up static descriptions for every clock element, then exposes them through `disp_cc_milos_clocks[]`, `disp_cc_milos_resets[]`, and `disp_cc_milos_gdscs[]`. `disp_cc_milos_probe()` does not perform local mapping or PLL programming; it forwards the descriptor to `qcom_cc_probe()`. The framework is expected to configure `disp_cc_pll0`, apply the critical-CBCR policy, invoke `disp_cc_milos_clk_regs_configure()`, and register all clock, reset, and GDSC objects. After probe, normal clock operations are driven through the common clock framework and the rate tables embedded in the `clk_rcg2` definitions.

## Dependencies
- Qualcomm common clock support headers: `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap*.h`, `reset.h`, and `gdsc.h`.
- Device-tree identifiers from `dt-bindings/clock/qcom,milos-dispcc.h`.
- External clock providers referenced by DT index: `bi_tcxo`, `sleep_clk`, `gcc_disp_gpll0_clk`, `dsi0_phy_pll_out_*`, and `dp0_phy_pll_*`.
- The platform clock framework path behind `qcom_cc_probe()`.

## Integration points
- Matches `qcom,milos-dispcc` in the OF table and registers through `module_platform_driver`.
- Supplies clock IDs for MDSS core paths, RSCC-related clocks, DPTX0 clocks, and persistent roots such as sleep/XO.
- Exposes three reset entries: MDSS core, MDSS core int2, and RSCC.
- Exposes two GDSCs for display core and display core int2 power islands.
- `use_rpm = true` ties this clock controller into Qualcomm RPM-managed resource sequencing.

## Risks
- The driver relies heavily on shared framework behavior; regressions in `qcom_cc_probe()` or driver-data handling would affect probe with little file-local protection.
- Only one PLL is local, but the clock tree depends on several external PHY/GCC clocks; missing or reordered DT parents will break rate selection or handoff.
- The critical CBCR list keeps sleep/XO roots on, which is necessary for stability but can hide reference-management issues.
- The `DISP_CC_MISC_CMD` MDP gating write is opaque without hardware docs; changing the bit or dropping the hook may degrade power behavior or clock-halting semantics.
- Read-only divider registrations imply some divisors are hardware-owned; software consumers cannot fully validate the downstream link rate from this file alone.

## Test/build signals
- Build signal is straightforward compilation and module registration via `module_platform_driver(disp_cc_milos_driver)`.
- Probe signal is successful `qcom_cc_probe()` completion with all clocks, resets, and both GDSCs registered.
- The presence of `driver_data` with PLL and CBCR metadata indicates the intended runtime path includes framework-managed PLL programming rather than manual probe code.
- There are no explicit unit tests; practical validation is successful MDSS/DSI/DP bring-up and correct operation of always-on sleep/XO roots.
