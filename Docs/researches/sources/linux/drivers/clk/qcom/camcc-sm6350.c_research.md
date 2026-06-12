# Research: sources/linux/drivers/clk/qcom/camcc-sm6350.c

## Purpose
This file implements the SM6350 camera clock controller. It defines the CAM_CC clock graph, programs four PLLs for the camera subsystem, registers both clock-provider handles and direct `clk_hw` entries, and exposes the camera GDSCs needed to power BPS, IPE, IFE, and the shared titan top domain.

## Important APIs/Data Structures
- `struct clk_alpha_pll` models four PLLs: FABIA-based `camcc_pll0`, `camcc_pll1`, `camcc_pll3`, and an AGERA-style `camcc_pll2`.
- PLL outputs are split across `struct clk_alpha_pll_postdiv` and one `struct clk_fixed_factor` (`camcc_pll2_out_early`), which shows that not every exported clock is a programmable post-divider.
- The file defines several parent maps and parent-data arrays to encode hardware mux values and their backing clock objects.
- `struct freq_tbl` tables express allowable rates for each root clock generator.
- `struct clk_rcg2` instances provide source clocks for BPS, CAMNOC, CCI, CPAS, CSI PHY timers, ICP, IFE, IPE, JPEG, LRME, and sensor MCLK blocks.
- The descriptor uses both `clks` and `clk_hws`: `camcc_sm6350_desc` publishes `camcc_sm6350_clocks[]` plus `camcc_sm6350_hws[]`, which allows a mix of regmap-backed clocks and direct hardware clock handles.
- `struct gdsc` objects define `bps_gdsc`, `ipe_0_gdsc`, `ife_0_gdsc`, `ife_1_gdsc`, `ife_2_gdsc`, and `titan_top_gdsc`.

## Control Flow
1. Static declarations build the entire clock/power topology ahead of probe.
2. Probe enters at `camcc_sm6350_probe()` and first maps the hardware block through `qcom_cc_map()`.
3. Probe programs the PLLs with helper APIs matching each PLL type: `clk_fabia_pll_configure()` for PLL0/1/3 and `clk_agera_pll_configure()` for PLL2.
4. Once the sources are initialized, `qcom_cc_really_probe()` registers the clocks and GDSCs described in `camcc_sm6350_desc`.
5. The descriptor includes both `clk_hws` and `clks`, so registration covers clocks referenced as plain `clk_hw` objects in addition to `clk_regmap` instances.
6. Platform binding is driven by OF compatible `"qcom,sm6350-camcc"` and driver name `sm6350-camcc`.

## Dependencies
- Qualcomm clock framework internals from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `common.h`, and `gdsc.h`.
- DT clock ids from `dt-bindings/clock/qcom,sm6350-camcc.h`.
- `regmap` with a 32-bit, stride-4 layout and `max_register = 0x16000`.
- Consumers in camera drivers depend on the exact ordering of the exported clock ids and the presence of the titan-top-rooted GDSCs.

## Integration Points
- Exposes the main clocks used by SM6350 camera processing blocks and sensor interfaces.
- Exposes several child power domains under `titan_top_gdsc`, which ties this driver into generic power domain sequencing for camera hardware.
- Integrates with code paths that prefer `clk_hw` handles directly, not just regmap-backed clock descriptors, because the descriptor publishes both forms.
- Uses `CLK_SET_RATE_PARENT` pervasively so consumer rate changes can reach the upstream PLLs.

## Risks
- The mixed `clk_hws` and `clks` registration path adds another place for index mismatches or incomplete descriptor updates.
- `camcc_pll2` uses a different PLL family and a fixed-factor early output. Refactors that assume all outputs are post-dividers would be incorrect here.
- The file exposes no reset map, so reset sequencing is either handled elsewhere or unavailable through this controller; that assumption is implicit and easy to miss.
- Manual frequency tables and parent maps remain the main correctness hazard. One incorrect selector value can break a narrow subset of camera functions without obvious build-time failure.
- Large camera clock files tend to regress through copy/paste edits; names here also differ between `camcc_` and `CAMCC_` conventions, which can obscure mismatched references.

## Test/Build Signals
- Build signal: successful compilation requires the SM6350 binding header and Qualcomm clock helper APIs to match the declared arrays and helper calls.
- Probe-time signal: `qcom_cc_map()` and the four PLL configure calls must succeed before descriptor registration can complete.
- Registration signal: `qcom_cc_really_probe()` must accept both the `clk_hws` and `clks` inventory along with the six GDSCs.
- No file-local tests are present; validation comes from kernel build success and runtime behavior of camera blocks, especially those using `camcc_pll2_out_early` or the extra IFE GDSC.
