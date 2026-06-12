# Research: sources/linux/drivers/clk/qcom/camcc-sm8250.c

## Purpose
This file implements the Qualcomm camera clock controller driver for the SM8250 SoC. It defines the full CAM_CC clock tree exposed to the common clock framework, including PLLs, root clock generators, branch gates, reset lines, and GDSC power domains used by camera blocks such as BPS, IFE, IPE, SBI, CSI timers, and sensor master clocks.

## Important APIs/Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` model five camera PLLs and their post-divided outputs. SM8250 mixes Lucid PLLs for `cam_cc_pll0`, `1`, `3`, and `4` with a Zonda PLL for `cam_cc_pll2`.
- `struct alpha_pll_config` instances such as `cam_cc_pll0_config` through `cam_cc_pll4_config` hold the register programming values applied during probe.
- `struct parent_map` and `struct clk_parent_data` arrays (`cam_cc_parent_map_0` through `_6`) define the selectable parents for each RCG. These maps tie RCGs to `bi_tcxo`, `sleep_clk`, and specific PLL outputs such as `cam_cc_pll0_out_even` or `cam_cc_pll2_out_main`.
- `struct freq_tbl` tables back the `struct clk_rcg2` source clocks. Each RCG has a `cmd_rcgr` register offset and a frequency plan that chooses a parent plus divider state.
- `struct clk_branch` objects gate the leaf clocks for camera IP blocks. Nearly all branch and source clocks use `CLK_SET_RATE_PARENT`, so rate changes propagate upward into their selected source clock and PLL.
- `struct gdsc` instances define six power domains: `bps_gdsc`, `ipe_0_gdsc`, `sbi_gdsc`, `ife_0_gdsc`, `ife_1_gdsc`, and `titan_top_gdsc`.
- `struct qcom_reset_map`, `struct regmap_config`, and `struct qcom_cc_desc` package resets, register limits, clock arrays, and GDSCs for the shared Qualcomm clock-controller helpers.

## Control Flow
The file is declarative until probe. Static initialization builds the clock graph in layers:
1. PLLs and post-dividers are declared first, with direct `bi_tcxo` or `sleep_clk` ancestry.
2. Parent maps and frequency tables define the legal source selections for each `clk_rcg2`.
3. RCG source clocks drive branch clocks for each camera hardware block.
4. GDSCs, reset offsets, and the top-level `cam_cc_sm8250_desc` bundle all exported objects.

At runtime, `cam_cc_sm8250_probe()` performs the operational setup:
1. `qcom_cc_map()` creates a regmap for the CAM_CC register region using `cam_cc_sm8250_regmap_config`.
2. The probe explicitly programs every PLL with `clk_lucid_pll_configure()` or `clk_zonda_pll_configure()`.
3. `qcom_cc_really_probe()` registers all clocks, resets, and power domains with the kernel using `cam_cc_sm8250_desc`.

Unlike later CAM_CC drivers, this probe path does not use `qcom_cc_probe()` plus driver data for bulk PLL handling; it configures each PLL manually before registration.

## Dependencies
- Linux clock framework headers: `<linux/clk-provider.h>`.
- Platform and MMIO support: `<linux/platform_device.h>`, `<linux/regmap.h>`.
- Qualcomm camera clock ID bindings: `<dt-bindings/clock/qcom,camcc-sm8250.h>`.
- Qualcomm internal clock helpers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Shared helper APIs used directly in probe: `qcom_cc_map()`, `qcom_cc_really_probe()`, `clk_lucid_pll_configure()`, and `clk_zonda_pll_configure()`.

## Integration Points
- Device tree integration is through `.compatible = "qcom,sm8250-camcc"` in `cam_cc_sm8250_match_table`.
- External parent clocks come from firmware clock names `bi_tcxo` and `sleep_clk`.
- Clock IDs exported in `cam_cc_sm8250_clocks[]` must stay aligned with the dt-binding header because consumers index this array via those IDs.
- Reset IDs in `cam_cc_sm8250_resets[]` and GDSC indices in `cam_cc_sm8250_gdscs[]` likewise depend on the shared binding contract.
- Downstream camera subsystems such as BPS, IFE, IPE, SBI, CSI PHY timer consumers, and MCLK consumers depend on the specific branch clocks registered here.

## Risks
- The file is offset-heavy. A wrong `cmd_rcgr`, branch halt register, reset offset, or GDSC offset silently misroutes clock or reset control.
- SM8250 uses multiple PLL families in one driver. Confusing Lucid and Zonda programming or parent selection would break rate generation in ways that may only appear under specific camera workloads.
- The clock ID array is large and sparse; any mismatch with the dt-binding enum would register the wrong hardware under a valid consumer ID.
- Most clocks propagate rate changes to parents. That is correct for dynamic frequency scaling, but it increases the chance that one consumer changes rates for another shared path if parent topology is misunderstood.
- Probe performs explicit PLL programming before registration. Future refactors toward shared driver-data helpers could regress ordering if not preserved.

## Test/Build Signals
- Build signal: successful compilation requires the SM8250 dt-binding header and the Qualcomm clock helper headers referenced at the top of the file.
- Registration signal: the probe should succeed only if `qcom_cc_map()` can access registers up to `0xe004`, matching `cam_cc_sm8250_regmap_config.max_register`.
- Runtime signal: camera consumers should be able to request named CAM_CC clocks, deassert resets, and power up GDSCs without registration failures.
- Sanity signal: because probe configures PLLs explicitly, boot logs or clk debug output should show all five PLLs registered and their derived branches available after `qcom_cc_really_probe()`.
