# Research: sources/linux/drivers/clk/rockchip/clk-rk3128.c

## Purpose
This file implements the RK3128-family CRU description for Linux, covering both RK3126 and RK3128 variants. It provides shared PLL/CPU definitions, common peripheral clocks, variant-specific branch tables, and the initialization flow that selects the right topology for the compatible string.

## Important APIs/data structures
- `rk3128_pll_rates[]` is the PLL frequency table shared across the family.
- `rk3128_cpuclk_rates[]` and `rk3128_cpuclk_data` define valid CPU clock transition settings for `armclk`.
- `common_clk_branches[]` contains the shared clock tree used by both RK3126 and RK3128.
- `rk3126_clk_branches[]` and `rk3128_clk_branches[]` hold the small variant-specific additions layered on top of the common tree.
- `rk3128_pll_clks[]` describes the PLL blocks.
- Fracmux helper branches for I2S, SPDIF, and UART clocks support the composite fractional audio/UART definitions in the common table.
- `rk3128_critical_clocks[]` lists clocks that should remain protected after registration.

## Control flow
The central helper is `rk3128_common_clk_init(np, soc_nr_clks)`. It maps the CRU register space, computes the larger of the shared and variant-specific clock-ID spaces, creates a `rockchip_clk_provider`, registers PLLs and all entries from `common_clk_branches[]`, registers `armclk`, and installs software-reset and restart-notifier support.

`rk3126_clk_init()` computes the max ID for `rk3126_clk_branches[]`, calls the common initializer, registers only the RK3126-specific branch additions, protects the critical clocks, and publishes the provider.

`rk3128_clk_init()` follows the same pattern but uses `rk3128_clk_branches[]`. The result is a two-layer topology: one shared base and one small variant delta chosen by DT compatible string.

## Dependencies
- Linux device-tree mapping helpers and MMIO support.
- Rockchip clock-core declarations from `clk.h`.
- Clock ID definitions from `dt-bindings/clock/rk3128-cru.h`.
- Shared RK2928 register-layout macros reused across several older Rockchip CRUs.

## Integration points
- `CLK_OF_DECLARE(rk3126_cru, "rockchip,rk3126-cru", rk3126_clk_init)` and `CLK_OF_DECLARE(rk3128_cru, "rockchip,rk3128-cru", rk3128_clk_init)` connect the file to two DT compatibles.
- Downstream consumers include CPU DVFS, VOP/video paths, UARTs, I2S/SPDIF, MMC, GMAC, and the optional RK3128 SFC/GPS/HDMI-related clocks.
- Software reset and restart integration are installed in the shared init path, so both variants inherit the same reboot/reset behavior.

## Risks
- The split between `common_clk_branches[]` and variant-only arrays is an integration hazard: moving or duplicating IDs incorrectly can desynchronize `soc_nr_clks` sizing and exported clock coverage.
- The file protects a small hand-picked set of clocks such as `pclk_pmu` and timer clocks; missing a required always-on clock could surface as boot instability rather than an obvious clock driver failure.
- Variant-specific branch differences are small, which makes accidental use of the wrong compatible or branch table easy to overlook in review.

## Test/build signals
- Build signal: both RK3126 and RK3128 compatible declarations must compile with the same source and the same dt-binding header.
- Probe signal: each compatible should instantiate a provider and expose the expected variant-only clocks in addition to the shared base clocks.
- Functional signals include CPU clock rate changes, UART/audio fractional clock operation, MMC timing clocks, and working SFC on RK3128-specific boards.
- Reset/restart behavior is also a direct runtime signal because the shared initializer wires those hooks.
