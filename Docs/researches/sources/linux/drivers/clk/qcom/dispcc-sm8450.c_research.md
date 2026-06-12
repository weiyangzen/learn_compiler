# Research: sources/linux/drivers/clk/qcom/dispcc-sm8450.c

## Purpose
This file implements the display clock controller for SM8450 and the closely related SM8475. It defines a dual-PLL DISP_CC block, a large clock tree spanning DSI and up to four DP PHY domains, two MDSS GDSCs, reset lines, and a probe path that switches PLL programming strategy based on the matched compatible.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` and `disp_cc_pll1` model Lucid Evo PLLs by default, while `sm8475_disp_cc_pll{0,1}_init` and `sm8475_disp_cc_pll{0,1}_config` provide alternate Lucid OLE programming metadata.
- Extensive `struct clk_rcg2` definitions cover AHB, byte, DP aux/link/pixel, ESC, MDP, pixel, rotator, sleep, XO, and vsync roots.
- `struct clk_regmap_div` instances provide byte and link divider stages.
- `struct clk_branch` leaves export functional MDSS clocks, duplicated interface-specific clocks, non-GDSC support clocks, and always-on references.
- `struct gdsc mdss_gdsc` and `mdss_int2_gdsc` represent two display power domains.
- `disp_cc_sm8450_desc`, `disp_cc_sm8450_clocks`, `disp_cc_sm8450_resets`, and `disp_cc_sm8450_gdscs` package the controller for the Qualcomm common clock core.
- Probe relies on runtime PM, `qcom_cc_map()`, `clk_lucid_evo_pll_configure()`, `clk_lucid_ole_pll_configure()`, `regmap_update_bits()`, `qcom_branch_set_clk_en()`, and `qcom_cc_really_probe()`.

## Control flow
The file statically defines a superset SM8450/SM8475 topology, including alternate parent maps for multiple DP PHY lanes and distinct always-on clock sources. `disp_cc_sm8450_probe()` first enables and resumes runtime PM, maps the registers, then checks whether the device is `qcom,sm8475-dispcc`. For SM8475 it replaces both PLL register tables and init descriptors with Lucid OLE variants and configures them using `clk_lucid_ole_pll_configure()`. Otherwise it programs the default Lucid Evo PLLs. It then enables MDP hardware clock gating with `regmap_update_bits(regmap, DISP_CC_MISC_CMD, 0x10, 0x10)`, forces the XO support clock on, registers all clocks/resets/GDSCs with `qcom_cc_really_probe()`, and releases runtime PM references through either the success or error path.

## Dependencies
- Linux common clock, regmap, error handling, and runtime PM infrastructure.
- Qualcomm helper headers `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `reset.h`, and `gdsc.h`.
- DT bindings from `dt-bindings/clock/qcom,sm8450-dispcc.h`.
- External clock providers for `bi_tcxo`, `bi_tcxo_ao`, `sleep_clk`, dual DSI PHYs, and four DP PHY link/divider domains.
- Device tree compatibility strings determine whether Lucid Evo or Lucid OLE PLL programming is used.

## Integration points
- Exports a large clock set to the display stack, including DP-oriented clocks that depend on up to four PHY providers.
- Publishes reset controls listed in `disp_cc_sm8450_resets` and two GDSCs for the split MDSS power topology.
- Integrates with runtime PM before accessing registers, unlike simpler DISP_CC drivers.
- Mutates the PLL descriptors in-place for SM8475, so probe-time compatibility changes affect both programming behavior and the common clock objects visible to consumers.
- Forces the XO support clock on and enables MDP hardware gating, making the driver responsible for part of the baseline display power/clock policy.

## Risks
- Probe rewrites `disp_cc_pll{0,1}` register tables and init pointers in place for SM8475. That is appropriate for a single matched instance but increases the risk of future stateful bugs if the code is generalized further.
- The parent maps for DP clocks are dense and non-linear, so a binding or DTS mismatch can route a valid clock request to the wrong PHY source rather than failing obviously.
- The file depends on runtime PM sequencing for safe register access; integration mistakes outside this driver can manifest as probe-time failures that look like clock bugs.
- As with SM8250, hardcoded support-clock register offsets and MDP-gating writes are easy to overlook when adapting the driver to another compatible.

## Test/build signals
- Static registration signals are the two-entry `disp_cc_sm8450_match_table`, the populated `disp_cc_sm8450_desc`, and `module_platform_driver(disp_cc_sm8450_driver)`.
- Runtime success requires PM runtime enable/resume, regmap mapping, compatible-specific PLL programming, the MDP gating write, the forced XO branch enable, and successful `qcom_cc_really_probe()`.
- The file has no dedicated tests; meaningful coverage requires runtime probe on both `qcom,sm8450-dispcc` and `qcom,sm8475-dispcc` systems because the PLL programming path differs substantially.
