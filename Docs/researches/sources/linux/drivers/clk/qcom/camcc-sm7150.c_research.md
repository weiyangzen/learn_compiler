# Research: sources/linux/drivers/clk/qcom/camcc-sm7150.c

## Purpose
This file implements the SM7150 camera clock controller. It models the CAM_CC clock tree for the platform, programs five PLL-derived sources, exposes clocks for a wide set of camera engines and interfaces, and registers multiple camera GDSCs beneath a titan top domain.

## Important APIs/Data Structures
- `struct clk_alpha_pll` instances define five PLLs. Most use the FABIA register layout, while `camcc_pll2` is programmed with AGERA ops.
- Unlike some newer files, several derived outputs here are `struct clk_fixed_factor` clocks (`camcc_pll0_out_even`, `camcc_pll0_out_odd`, `camcc_pll1_out_even`, `camcc_pll2_out_early`, `camcc_pll3_out_even`, `camcc_pll4_out_even`) rather than programmable post-dividers.
- `camcc_pll2_out_aux` and `camcc_pll2_out_main` are explicit `struct clk_alpha_pll_postdiv` outputs, showing a mixed strategy for exported PLL derivatives.
- Root sources are built with `struct clk_rcg2` and frequency tables for BPS, CAMNOC, CCI, CPAS, ICP, IFE, IPE, JPEG, LRME, MCLK, sleep, XO, and CSI-related paths.
- `camcc_sm7150_desc` publishes both `clk_hws` and regmap-backed `clks`, plus six GDSCs.
- GDSCs include `camcc_bps_gdsc`, `camcc_ife_0_gdsc`, `camcc_ife_1_gdsc`, `camcc_ipe_0_gdsc`, `camcc_ipe_1_gdsc`, and `camcc_titan_top_gdsc`; some have `HW_CTRL | POLL_CFG_GDSCR`, not just polling.

## Control Flow
1. The bulk of the file is static description data: PLL configs, fixed-factor outputs, post-dividers, mux maps, rate tables, RCGs, branch clocks, and power domains.
2. `camcc_sm7150_probe()` maps the CAM_CC MMIO space via `qcom_cc_map()`.
3. Probe configures PLL0, PLL1, PLL3, and PLL4 with `clk_fabia_pll_configure()`, and PLL2 with `clk_agera_pll_configure()`.
4. Probe explicitly keeps one branch enabled by calling `qcom_branch_set_clk_en(regmap, 0xc1a0)` for `CAMCC_GDSC_CLK`, indicating this clock is critical for stable power-domain behavior.
5. Probe then registers the full descriptor through `qcom_cc_really_probe()`.
6. OF matching is based on `"qcom,sm7150-camcc"` and wrapped in a standard `module_platform_driver()`.

## Dependencies
- Linux clock framework plus Qualcomm-specific helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, and `gdsc.h`.
- DT clock ids from `dt-bindings/clock/qcom,sm7150-camcc.h`.
- Multiple firmware parent inputs are referenced: `bi_tcxo`, `bi_tcxo_ao`, and `sleep_clk`.
- `regmap` access is defined with `max_register = 0xd024`.

## Integration Points
- Provides clocks to sensor interfaces, CAMNOC, BPS, IFE, IPE, JPEG, LRME, ICP, and always-on utility paths such as sleep/XO-derived clocks.
- Connects to generic power-domain control through titan top and child GDSCs, with some domains advertising hardware-controlled behavior.
- Publishes both `clk_hw` and `clk_regmap` inventories, which broadens how downstream kernel code can reference the clock objects.
- The explicit always-on branch suggests a dependency between clock gating and GDSC control that other camera drivers or power-management code rely on.

## Risks
- The file mixes fixed-factor PLL derivatives and configurable post-dividers; assuming a uniform output model would introduce bugs.
- The probe sequence configures `camcc_pll4` using `camcc_pll3_config`. That may be intentional shared programming, but it is a maintenance hotspot because it looks like a copy/paste mistake.
- Hardware-controlled GDSCs can hide ordering issues during review because software may not be the sole owner of state transitions.
- The forced-on `CAMCC_GDSC_CLK` is easy to overlook. Removing or relocating that write could destabilize power-domain operation without obvious compile failures.
- As with the other CAM_CC drivers, most correctness is encoded in large declarative tables, so indexing or mux-value mistakes are high-risk and low-visibility.

## Test/Build Signals
- Build signal: successful compile requires consistent SM7150 binding ids, Qualcomm helper definitions, and support for both `clk_hws` and regmap-backed clocks in the descriptor.
- Probe-time signal: mapping must succeed, the PLL helpers must program all five PLLs, and the `qcom_branch_set_clk_en()` write must hit a valid register before registration proceeds.
- Runtime signal: consumers need the always-on GDSC clock and the hardware-controlled domains to behave correctly under camera power sequencing.
- No dedicated tests are embedded here; validation is by kernel build plus real hardware bring-up across the blocks behind the published clocks and GDSCs.
