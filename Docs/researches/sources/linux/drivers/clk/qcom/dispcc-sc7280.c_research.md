# Research: sources/linux/drivers/clk/qcom/dispcc-sc7280.c

## Purpose
This driver describes the SC7280 display clock controller. It supports a richer topology than SC7180 by combining one Lucid PLL with DP, eDP, and DSI external PHY sources, plus RSCC, sleep, and display-core power domain handling.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` and `disp_cc_pll0_config` define a Lucid PLL targeting a 1520 MHz configuration.
- Parent maps/data support DP PHY, eDP PHY, DSI PHY, GCC display GPLL0, and TCXO inputs.
- `struct clk_rcg2` objects provide source clocks for AHB, byte, DP/eDP aux-link-pixel paths, ESC, MDP, pclk, rot, vsync, and sleep.
- `struct clk_regmap_div` objects create byte, DP link, and eDP link divider views.
- `struct clk_branch` objects gate every functional branch, including separate RSCC AHB/VSYNC paths and a non-GDSC AHB branch.
- `struct gdsc disp_cc_mdss_core_gdsc` models the display core power domain and uses `RETAIN_FF_ENABLE`.
- `disp_cc_sc7280_resets[]` exports core and RSCC resets.
- Probe manually maps registers, configures the PLL with `clk_lucid_pll_configure()`, forces the XO CBCR on with `qcom_branch_set_clk_en(regmap, 0x5008)`, and calls `qcom_cc_really_probe()`.

## Control flow
The file statically defines the full SC7280 clock graph and then uses a custom probe sequence. `disp_cc_sc7280_probe()` maps the register space, programs `disp_cc_pll0` from the baked-in Lucid configuration, enables the XO branch unconditionally, and hands the full descriptor to `qcom_cc_really_probe()`. After registration, consumer-driven clock operations rely on the rate tables and mux definitions declared earlier, including the distinction between DP and eDP source families.

## Dependencies
- Qualcomm clock support headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree IDs from `dt-bindings/clock/qcom,dispcc-sc7280.h`.
- External parent clocks resolved by firmware names: `bi_tcxo`, `gcc_disp_gpll0_clk`, DP PHY clocks, eDP PHY clocks, and DSI0 PHY clocks.
- Shared helpers `qcom_cc_map()`, `clk_lucid_pll_configure()`, `qcom_branch_set_clk_en()`, and `qcom_cc_really_probe()`.

## Integration points
- OF match entry is `qcom,sc7280-dispcc`.
- The clock table exposes both DP and eDP paths, making this driver a bridge between MDSS and multiple display-output PHY subsystems.
- One GDSC and two resets are registered and available to dependent display logic.
- The XO root is explicitly forced on during probe, signaling an always-on integration requirement outside normal consumer votes.

## Risks
- The file multiplexes across DP, eDP, and DSI parent families, so a single bad parent map can break only one transport while leaving the rest apparently healthy.
- Manual XO enablement is a raw register policy that can drift from hardware revisions or framework expectations.
- Link dividers are read-only for DP/eDP, limiting what software can infer or correct when link rates mismatch downstream.
- Because RSCC, sleep, and non-GDSC AHB clocks are all represented, power-state bugs can cross the boundary between display data paths and control/retention paths.
- Custom probe sequencing means PLL programming must remain in sync with descriptor registration order.

## Test/build signals
- Build signal is successful compilation and module registration as `disp_cc-sc7280`.
- Probe signal is successful regmap mapping, Lucid PLL programming, XO branch enable, and `qcom_cc_really_probe()` completion.
- Runtime validation should include DP, eDP, and DSI display modes plus suspend/resume or retention scenarios that exercise the GDSC and RSCC clocks.
- No self-tests are present; the strongest signals are clean clock registration and stable display operation across the supported transport options.
