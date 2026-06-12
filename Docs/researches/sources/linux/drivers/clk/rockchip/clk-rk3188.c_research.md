# Research: sources/linux/drivers/clk/rockchip/clk-rk3188.c

## Purpose
This file describes the RK3066A/RK3188 family CRU clocks. It supports multiple related compatibles from one source file by combining shared branch definitions with variant-specific PLL, CPU-clock, and peripheral topology, then exposing the chosen provider during early boot.

## Important APIs/data structures
- `rk3188_pll_rates[]` is the primary PLL rate table used by both RK3066A-style and RK3188-style PLL descriptors.
- `rk3066_cpuclk_rates[]` with `rk3066_cpuclk_data`, and `rk3188_cpuclk_rates[]` with `rk3188_cpuclk_data`, encode two different CPU clock programming models for the family variants.
- `common_clk_branches[]` contains clocks shared by the family.
- `rk3066a_clk_branches[]` adds RK3066A-specific peripherals and clocking layout; `rk3188_clk_branches[]` adds the RK3188-specific topology.
- `rk3066_pll_clks[]` and `rk3188_pll_clks[]` define the different PLL block sets.
- `rk3188_critical_clocks[]` is the keep-enabled list used for all variants initialized here.
- Variant init logic uses CCF APIs `__clk_lookup()`, `clk_get_rate()`, and `clk_set_parent()` in addition to the Rockchip helper layer.

## Control flow
`rk3188_common_clk_init(np, soc_nr_clks)` performs the shared setup. It maps the CRU registers, allocates the Rockchip provider with capacity for the larger of the common and variant-specific clock spaces, registers `common_clk_branches[]`, and installs software-reset and restart-notifier support.

`rk3066a_clk_init()` calls the common initializer, then registers `rk3066_pll_clks[]`, the RK3066A-specific branches, and an `armclk` instance wired to the RK3066A CPU tables before protecting critical clocks and publishing the provider.

`rk3188a_clk_init()` performs the RK3188A-specific setup: it registers RK3188 PLLs, RK3188 branch clocks, and the RK3188 CPU clock tables. After that it explicitly reparents `aclk_cpu_pre` from APLL to GPLL by looking up both clocks and calling `clk_set_parent()`, then restores the previous rate. This is a nontrivial post-registration fixup unique to the RK3188 path.

`rk3188_clk_init()` further mutates the RK3188 PLL rate tables before delegating to `rk3188a_clk_init()`: it walks every PLL rate table entry and sets `rate->nb = 1` for each valid rate. That indicates the plain `"rockchip,rk3188-cru"` path wants notifier-enabled PLL rates before using the RK3188A initialization sequence.

## Dependencies
- Linux common clock framework APIs from `<linux/clk.h>` and `<linux/clk-provider.h>`.
- OF and MMIO helpers for register mapping.
- Rockchip clock macros and helpers from `clk.h`.
- Clock IDs from `dt-bindings/clock/rk3188-cru-common.h`.

## Integration points
- Exported through three compatibles: `CLK_OF_DECLARE(rk3066a_cru, "rockchip,rk3066a-cru", ...)`, `CLK_OF_DECLARE(rk3188a_cru, "rockchip,rk3188a-cru", ...)`, and `CLK_OF_DECLARE(rk3188_cru, "rockchip,rk3188-cru", ...)`.
- Integrates with a broad older-Rockchip peripheral set: LCDC, CIF, I2S, SPDIF, UART, HDMI, GPU, HSADC, MMC, USB OTG, and PMU-adjacent clocks.
- Uses GRF status offsets `RK3066_GRF_SOC_STATUS` and `RK3188_GRF_SOC_STATUS` depending on variant when registering PLLs.
- Reset and restart hooks are installed in the shared initializer, so every compatible gets the same base reset behavior.

## Risks
- This file has the most variant-specific control flow of the group. Shared tables, two CPU clock models, two PLL descriptor arrays, and three DT entry points increase the chance of cross-variant regressions.
- The explicit `aclk_cpu_pre` reparenting is a behavioral dependency, not just data. If future refactors remove or reorder it, CPU/bus clocking can become unstable even if registration still succeeds.
- `rk3188_clk_init()` mutates the PLL rate tables in-place before calling the RK3188A path. That hidden side effect matters for notifier behavior and can be easy to miss when reasoning about initialization.

## Test/build signals
- Build signal: all three compatibles must compile from one source using the shared dt-binding header and common Rockchip macros.
- Probe signal: boards with RK3066A, RK3188A, and RK3188 compatibles should each instantiate the provider and expose variant-appropriate clocks.
- Runtime signals include successful CPU rate changes, stable bus clocks after `aclk_cpu_pre` reparenting, working display/audio/media peripherals, and functional reboot/reset handling.
