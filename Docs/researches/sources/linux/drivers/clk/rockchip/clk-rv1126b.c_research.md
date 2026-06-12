# Research: sources/linux/drivers/clk/rockchip/clk-rv1126b.c

## Purpose
This file is the RV1126B clock-controller description for the Rockchip common clock framework. It declares PLL rate tables, CPU clock rate tables, parent-name arrays, and a very large `rockchip_clk_branch` inventory, then wires them into the RV1126B CRU initialization path.

## Important APIs/data structures
- `struct rockchip_pll_rate_table rv1126b_pll_rates[]`: valid PLL programming points for `gpll`, `cpll`, `aupll`, and `dpll`.
- `struct rockchip_cpuclk_rate_table rv1126b_cpuclk_rates[]`: parent-rate to divider settings for `armclk`.
- `PNAME(...)` arrays: parent topology for mux and composite clocks.
- `struct rockchip_pll_clock rv1126b_pll_clks[]`: PLL registration metadata consumed by `rockchip_clk_register_plls()`.
- `struct rockchip_clk_branch rv1126b_clk_branches[]`: the main clock tree definition using `COMPOSITE*`, `MUX`, `DIV`, `GATE`, and `FACTOR` macros from `clk.h`.
- `static struct rockchip_clk_branch rv1126b_armclk`: special branch used by `rockchip_clk_register_armclk_multi_pll()`.
- `rv1126b_clk_init()`: SoC init entry point.

## Control flow
- Static tables describe the complete RV1126B CRU layout before runtime.
- `rv1126b_clk_init()` computes the clock ID span with `rockchip_clk_find_max_clk_id()`, maps registers with `of_iomap()`, and allocates a provider via `rockchip_clk_init()`.
- It registers PLLs, then generic branches, then the special ARM clock, in that order.
- It installs the reset controller through `rv1126b_rst_init()`, registers a restart handler via `rockchip_register_restart_notifier()`, and exposes the provider with `rockchip_clk_of_add_provider()`.
- It finishes by forcing several PVTPLL source selects with raw `writel_relaxed()` calls, which is SoC-specific post-init state programming.
- The init path is reachable both through `CLK_OF_DECLARE(rv1126b_cru, ...)` for early DT init and through a builtin platform driver that calls the same initializer from `clk_rv1126b_probe()`.

## Dependencies
- Linux clock and OF infrastructure: `<linux/clk-provider.h>`, `<linux/of*.h>`, platform driver support, syscore support.
- Rockchip common clock helpers from `clk.h` and implementations in `clk.c`.
- Reset definitions from `<dt-bindings/clock/rockchip,rv1126b-cru.h>` and reset hookup via `rv1126b_rst_init()`.

## Integration points
- Depends on the generic Rockchip provider APIs in `sources/linux/drivers/clk/rockchip/clk.c`.
- Publishes clocks to DT consumers matching `"rockchip,rv1126b-cru"`.
- Hands reset ownership to `rst-rv1126b.c` through `rv1126b_rst_init()`.
- Uses the shared restart path by pointing `rockchip_register_restart_notifier()` at `RV1126B_GLB_SRST_FST`.

## Risks
- The file is table-heavy; a single wrong register offset, parent list, or clock ID silently miswires consumers.
- Dual initialization paths (`CLK_OF_DECLARE` and builtin platform driver) rely on the platform framework not reinitializing the same hardware unexpectedly.
- Raw post-init PVTPLL writes bypass helper abstractions, so register layout changes would need manual updates.
- Fractional and parent-rate relationships are complex; invalid table entries can produce hard-to-debug rate or jitter issues.

## Test/build signals
- Build signal is mainly compile-time: this file must match the IDs and macros in the RV1126B dt-binding header and `clk.h`.
- Runtime validation comes from successful CRU probing, DT clock-provider registration, and correct rates/gating for downstream devices.
- Reset and reboot behavior are indirectly validated through `rv1126b_rst_init()` and the registered restart notifier.
