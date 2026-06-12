# Research: sources/linux/drivers/clk/qcom/dispcc-sm8250.c

## Purpose
This file implements the high-end SM8250-family display clock controller and also serves compatible variants such as SC8180X, SM8150, and SM8350. It defines a large dual-PLL display clock tree covering dual DSI, multiple DP/DPTX paths, eDP, resets, one MDSS GDSC, and variant-specific probe fixups.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` and `disp_cc_pll1` are the main Lucid-family PLLs, with mutable `disp_cc_pll{0,1}_config` and `disp_cc_pll{0,1}_init` objects used for variant adjustments.
- Multiple `struct clk_rcg2` instances define roots for byte, DP aux/link/pixel, eDP aux/link/pixel, ESC, MDP, pixel, rotator, and vsync clocks across several PHYs.
- Several `struct clk_regmap_div` instances model byte and link dividers, and some are conditionally removed from the exported clock table for older variants.
- `struct clk_branch` objects export a large set of leaf clocks, including `disp_cc_mdss_non_gdsc_ahb_clk`, RSCC clocks, and multiple DP/eDP interface clocks.
- `struct gdsc mdss_gdsc` models the display power domain.
- `disp_cc_sm8250_clocks`, `disp_cc_sm8250_resets`, `disp_cc_sm8250_gdscs`, and `disp_cc_sm8250_desc` are the static registration tables.
- Probe uses runtime PM APIs, `qcom_cc_map()`, variant-specific PLL configuration helpers such as `clk_lucid_pll_configure()` and `clk_lucid_5lpe_pll_configure()`, raw struct mutation for variant fixes, `regmap_update_bits()`, `qcom_branch_set_clk_en()`, and `qcom_cc_really_probe()`.

## Control flow
The file first declares a superset clock topology that can describe several closely related SoCs. `disp_cc_sm8250_probe()` then performs runtime-PM bring-up with `devm_pm_runtime_enable()` and `pm_runtime_resume_and_get()`, maps the register block, and applies compatibility-specific mutations. For SC8180X/SM8150 it switches PLL ops to Trion-compatible handlers, rewires some interface clock parents, and removes divider clocks from the exported table. For SM8350 it adjusts many register offsets once, widens divider widths, retargets the AHB RCG offset, switches to Lucid 5LPE PLL ops/VCO tables, and removes eDP GTC clocks. After variant patching it programs the PLLs with the appropriate helper, enables MDP hardware gating, forces the XO support clock on, registers the controller through `qcom_cc_really_probe()`, and drops the runtime-PM reference.

## Dependencies
- Linux common clock, regmap, and runtime PM infrastructure.
- Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT bindings from `dt-bindings/clock/qcom,dispcc-sm8250.h`.
- External clock providers for TCXO, dual DSI PHYs, DP PHYs, DPTX PHYs, and eDP PHY outputs.
- Device tree compatibility strings drive substantial probe-time behavior changes.

## Integration points
- Exports a superset clock table used by several SoCs; compatibility matching decides which subset is valid at runtime.
- Publishes reset controls listed in `disp_cc_sm8250_resets` and a single `mdss_gdsc` power domain.
- Integrates with runtime PM before any MMIO access, unlike simpler DISP_CC drivers.
- Mutates parent pointers and even nulls clock-table entries during probe, so integration with consumers depends on the matched compatible, not just the static source text.
- Relies on several external PHY clock namespaces, making it a central coordination point for large display pipelines.

## Risks
- Probe mutates global static structures and protects only one subset of offset changes with `static bool offset_applied`; this is safe for the intended single-driver lifetime, but it is stateful and fragile under future refactoring.
- The file supports four compatibles with divergent PLL ops, offsets, and clock availability, so copy-paste maintenance errors are more likely than in one-SoC drivers.
- Runtime removal of clock table entries to `NULL` means downstream assumptions about stable ID-to-clock mappings must be handled carefully by the Qualcomm common clock code.
- Probe touches raw register offsets and parent pointers after matching, so subtle regressions can appear only on one compatible even if the file still builds cleanly.

## Test/build signals
- Build-time signals are the broad `disp_cc_sm8250_match_table`, `disp_cc_sm8250_desc`, and `module_platform_driver(disp_cc_sm8250_driver)`.
- Runtime success requires PM runtime enable/resume, regmap mapping, variant fixup execution, PLL programming with the right helper, the hardware-gating write, the forced XO branch enable, and successful `qcom_cc_really_probe()`.
- There are no explicit tests; because of the compatibility fan-out, good validation requires runtime coverage on at least one representative system from each variant branch.
