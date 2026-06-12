# Research: sources/linux/drivers/clk/thead/clk-th1520-ap.c

## Purpose
This file implements the TH1520 clock controller for both the AP subsystem and a separate VO clock domain. It defines TH1520 PLLs, muxes, dividers, fixed-factor clocks, hundreds of gates, and a special glitchless CPU DVFS path for the C910 core clock.

## Important APIs/Data Structures
- Generic wrappers:
  - `struct ccu_common` stores the shared regmap, register offsets, and `clk_hw`.
  - `struct ccu_pll`, `struct ccu_div`, `struct ccu_mux`, and `struct ccu_gate` model the hardware clock primitives.
- PLL data is table driven via `struct ccu_pll_cfg`; CPU PLLs expose many target frequencies while GMAC/VIDEO/DPU/TEE PLLs use fixed tables.
- `c910_clk_ops` is the most specialized API surface: it implements glitchless DVFS by programming the inactive parent PLL and switching parent afterward.
- `struct th1520_plat_data` partitions the implementation into AP and VO compatible sets with separate clock arrays and counts.

## Control Flow
Registration flow:
1. `th1520_clk_probe()` selects `th1520_ap_platdata` or `th1520_vo_platdata` from the match table.
2. It maps MMIO, creates a regmap, allocates `clk_hw_onecell_data`, and registers PLLs, dividers, muxes, and gates in that order.
3. For the AP provider it also registers derived fixed-factor clocks (`osc12m`, `gmac_pll_clk_100m`, `emmc_sdio_ref_clk`) and attaches a clock notifier to `c910`.
4. Finally it publishes the OF onecell provider.

Runtime behavior:
- `ccu_div_*()` handles enable, parent selection, divider programming, and read-only divider cases.
- `ccu_pll_*()` disables VCO reset, polls `TH1520_PLL_STS` for lock, computes rates from integer/fractional fields, and chooses the nearest predefined configuration on rate requests.
- `c910_clk_determine_rate()` intentionally targets the inactive parent, and `c910_clk_set_rate_and_parent()` reprograms that parent then flips the mux.
- `c910_clk_notifier_cb()` keeps `c910_bus_clk` under `TH1520_C910_BUS_MAX_RATE` during CPU frequency transitions by adjusting the bus divider before and/or after rate changes.

## Dependencies
- Common clock framework, parent-data helpers, divider helpers, and notifier support.
- `regmap` MMIO access.
- TH1520 DT clock IDs from `dt-bindings/clock/thead,th1520-clk-ap.h`.

## Integration Points
- Publishes providers for `compatible = "thead,th1520-clk-ap"` and `compatible = "thead,th1520-clk-vo"`.
- The CPU DVFS path integrates with the kernel clock notifier mechanism rather than a custom cpufreq hook.
- Many gates are marked `CLK_IS_CRITICAL`, signalling that other TH1520 subsystems depend on the clock tree being initialized correctly before late consumers probe.

## Risks
- The file is a large static topology plus custom DVFS logic; small register-definition mistakes can affect many unrelated peripherals.
- `c910` rate switching assumes both CPU PLLs offer the same supported frequency set. Divergence would break the glitchless switching design.
- Divider programming toggles `div_en` bits around writes; if hardware requires stricter sequencing than modeled here, rate changes could glitch.
- The VO clock gates use register offsets `0x0` and `0x4` relative to the mapped base; that makes the correctness of the chosen compatible and register window especially important.

## Test/Build Signals
- Build-time signal is successful compilation under `CONFIG_CLK_THEAD_TH1520_AP` and proper linkage of both compatibles through one implementation.
- Runtime signals include successful provider registration, stable CPU DVFS with the notifier active, and PLL lock completion within the short timeout.
- There are no explicit selftests; failures will typically appear as boot-time probe errors, stuck PLL lock polling, or peripheral clocks missing on hardware.
