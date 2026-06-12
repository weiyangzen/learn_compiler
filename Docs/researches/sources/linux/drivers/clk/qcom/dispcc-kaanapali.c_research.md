# Research: sources/linux/drivers/clk/qcom/dispcc-kaanapali.c

## Purpose
This driver describes the Qualcomm display clock controller for the Kaanapali platform. It declares the DISP_CC clock tree, reset lines, and two display power domains so the common Qualcomm clock framework can expose MDSS, DSI, and four-way DP clocks to the rest of the kernel from the device tree compatible `qcom,kaanapali-dispcc`.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0`, `disp_cc_pll1`, and `disp_cc_pll2` model three PLLs with Taycan/Pongo register layouts and fixed `alpha_pll_config` tables.
- `struct parent_map` and `struct clk_parent_data` arrays encode mux inputs for TCXO, sleep clock, DSI PHY outputs, and four DP PHY link/VCO-div clocks.
- `struct clk_rcg2` instances implement rate generators for esync, AHB, byte, DP TX link/pixel, MDP, pixel, sleep, XO, and related sources. Several use `clk_byte2_ops`, `clk_dp_ops`, or `clk_pixel_ops`, which is the main hint for how the hardware interprets those selectors.
- `struct clk_regmap_div` instances create read-only or programmable post-dividers for byte/link paths.
- `struct clk_branch` instances gate the functional clocks consumed by MDSS blocks, RSCC, DPTX lanes, and always-on roots.
- `struct gdsc disp_cc_mdss_core_gdsc` and `disp_cc_mdss_core_int2_gdsc` represent two hardware-controlled display power domains.
- `struct qcom_cc_driver_data disp_cc_kaanapali_driver_data` supplies extra framework metadata: alpha PLLs, critical CBCRs, and a register hook.
- `clk_kaanapali_regs_configure()` uses `regmap_update_bits()` on `DISP_CC_MISC_CMD` to enable MDP clock gating.
- `struct qcom_cc_desc disp_cc_kaanapali_desc` is the aggregate descriptor consumed by `qcom_cc_probe()`.

## Control flow
The file is mostly declarative: parent maps and PLL configs come first, then source clocks (`clk_rcg2`), dividers, branch gates, GDSCs, reset maps, and finally the global clock table. Probe is intentionally thin. `disp_cc_kaanapali_probe()` passes the prepared descriptor to `qcom_cc_probe()`, which is expected to map registers, register clocks/resets/GDSCs, configure the listed PLLs from `driver_data`, mark critical CBCRs as always enabled, and call `clk_kaanapali_regs_configure()` to set the MDP clock-gating bit. Runtime clock selection then happens through the common clock framework using the declared mux and rate tables.

## Dependencies
- Linux clock framework headers and Qualcomm helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,kaanapali-dispcc.h`.
- External providers named by `.index` parent links: TCXO, AO TCXO, AHB clock, sleep clock, DP0-3 PHY clocks, and DSI0/1 PHY outputs.
- The generic Qualcomm CC helper path behind `qcom_cc_probe()`.

## Integration points
- Binds to the platform device via `of_match_table` entry `qcom,kaanapali-dispcc`.
- Exposes a large `disp_cc_kaanapali_clocks[]` table keyed by DT binding IDs, which downstream MDSS, DSI, DP, and RSCC consumers request by name/index.
- Publishes three reset lines: MDSS core, MDSS core int2, and RSCC.
- Publishes two display GDSCs that other subsystems can vote on through genpd integration.
- Sets `use_rpm = true`, so integration assumes RPM-mediated resources are part of the bring-up path.
- Critical clock CBCRs include sleep, XO, and RSCC AHB/VSYNC roots, showing which signals must survive independent consumer activity.

## Risks
- This file is highly table-driven; a wrong parent index or register offset will not fail loudly but will route the wrong source or gate the wrong branch.
- Multiple DP/DSI source permutations increase the chance of mismatched phy-clock wiring across link, pixel, and interface clocks.
- The custom `DISP_CC_MISC_CMD` programming is platform-specific. If omitted or changed incorrectly, MDP clock gating behavior could regress without an obvious compile-time signal.
- `use_rpm = true` means probe success also depends on the wider power-management environment, not just local clock registration.
- Critical CBCRs and hardware-controlled GDSCs can mask reference-counting mistakes because some paths remain on by policy.

## Test/build signals
- Build-time signal is successful compilation of this translation unit as part of the Qualcomm clock driver set; there are no self-tests in the file.
- Structural signals include `MODULE_DEVICE_TABLE(of, ...)`, `module_platform_driver(...)`, and a complete `qcom_cc_desc`, which indicate it is expected to be registered as a normal platform clock driver.
- Probe success depends on `qcom_cc_probe()` accepting the descriptor, resolving all parent providers from DT, and programming the three listed alpha PLLs.
- Runtime smoke signals would be successful registration of all DISP_CC clock IDs, resets, and both GDSCs plus stable display bring-up using DSI/DP/MDP paths.
