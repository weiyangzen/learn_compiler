# Research: sources/linux/drivers/clk/qcom/dispcc-sc7180.c

## Purpose
This file implements the DISP_CC clock controller for Qualcomm SC7180. It defines one Fabia PLL and its even post-divider, MDSS/DP/DSI/RSCC clocks, one display GDSC, and reset lines needed to operate the SC7180 display subsystem.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` models the Fabia PLL, while `struct clk_alpha_pll_postdiv disp_cc_pll0_out_even` exposes a separate even-divider output used as a mux parent.
- Parent maps/data route `bi_tcxo`, GCC display GPLL0, DP PHY link/VCO-div clocks, and DSI0 PHY outputs into the source muxes.
- `struct clk_rcg2` definitions cover AHB, byte, DP aux/crypto/link/pixel, ESC, MDP, pclk, rot, and vsync source clocks.
- `struct clk_regmap_div` definitions expose byte and DP-link dividers.
- `struct clk_branch` definitions gate the functional clocks, including non-GDSC AHB and RSCC VSYNC support.
- `struct gdsc mdss_gdsc` describes a single hardware-controlled display power domain.
- `disp_cc_sc7180_resets[]` publishes MDSS core and RSCC reset blocks.
- Probe uses `qcom_cc_map()`, creates a local `struct alpha_pll_config`, configures the Fabia PLL with `clk_fabia_pll_configure()`, and then calls `qcom_cc_really_probe()`.

## Control flow
The static portion declares the clock topology and registration tables. `disp_cc_sc7180_probe()` then performs a custom initialization path: it maps the controller, populates a temporary `alpha_pll_config` with the desired 1380 MHz settings, programs `disp_cc_pll0`, and finally registers the clock controller through `qcom_cc_really_probe()`. Unlike drivers that rely on `qcom_cc_probe()`, the PLL configuration lives directly in probe, so the initialization order is explicit and file-local.

## Dependencies
- Qualcomm clock infrastructure headers `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT clock IDs from `dt-bindings/clock/qcom,dispcc-sc7180.h`.
- External firmware-name parents: TCXO, GCC display GPLL0, DSI0 PHY clocks, and DP PHY clocks.
- Qualcomm helper APIs `qcom_cc_map()` and `qcom_cc_really_probe()`.

## Integration points
- Binds to `qcom,sc7180-dispcc`.
- Exposes clocks for MDSS, DP, DSI, rotator, and RSCC clients through `disp_cc_sc7180_clocks[]`.
- Publishes two reset controls and one `MDSS_GDSC` power domain.
- The post-divider clock `DISP_CC_PLL0_OUT_EVEN` is itself exposed through the clock table, allowing other in-driver muxes or external consumers to reference that generated output.

## Risks
- PLL configuration is assembled imperatively in probe, so future changes must keep the local temporary config synchronized with the hardware expectations of the static PLL object.
- `BRANCH_VOTED`/`BRANCH_HALT` differences are subtle; assigning the wrong halt-check strategy can create false timeouts or hide stuck clocks.
- External dependency names are string-based, so DT/provider drift is a runtime failure mode.
- The driver does not explicitly keep XO/sleep clocks on, so any hidden always-on requirement must be satisfied elsewhere.
- Since the file manually configures the PLL but not resets/GDSCs, partial initialization failures can be harder to reason about than in purely descriptor-driven drivers.

## Test/build signals
- Build signal is successful compilation and module registration.
- Probe signal requires successful regmap mapping, Fabia PLL programming, and `qcom_cc_really_probe()` registration.
- Runtime validation should cover both DSI- and DP-backed display paths, because the tree multiplexes between PHY-derived clocks and PLL/GPLL sources.
- No explicit tests are embedded; stable display bring-up and correct reset/GDSC registration are the main operational checks.
