# Research: sources/linux/drivers/clk/rockchip/clk-rk3308.c

## Purpose
This file defines the RK3308 CRU clock tree for Linux. It registers the SoC PLLs, CPU clock transition data, and a broad set of branch clocks with strong emphasis on audio-related fractional clocks, storage timing clocks, bus fabrics, and PMU-adjacent infrastructure.

## Important APIs/data structures
- `rk3308_pll_rates[]` is the shared PLL frequency table for APLL, DPLL, VPLL0, and VPLL1.
- `rk3308_cpuclk_rates[]` and `rk3308_cpuclk_data` define the supported `armclk` rate transitions and the relevant register fields.
- Numerous `PNAME(...)` arrays describe mux parents for UART, VOP, NAND/SDIO/eMMC, MAC, RTC32K, USB PHY reference, WiFi, PDM, many I2S TX/RX paths, and SPDIF TX/RX.
- `rk3308_pll_clks[]` declares the four PLL blocks.
- A large number of fracmux helper branches model the audio-heavy topology: UART fracmuxes, VOP fracmux, RTC32K fracmux, PDM fracmux, multiple 8-channel and 2-channel I2S fracmuxes, and SPDIF fracmuxes.
- `rk3308_clk_branches[]` is the main branch table, including audio domains, PMU-related gates, buses, and storage drive/sample clocks.
- `rk3308_critical_clocks[]` marks core bus and DDR-related clocks that must stay protected.

## Control flow
`rk3308_clk_init()` is the single initialization routine. It maps the CRU block with `of_iomap()`, sizes the provider from the highest ID referenced in `rk3308_clk_branches[]`, initializes the provider, registers PLLs, registers all branches, protects critical clocks, registers `armclk`, installs soft-reset support, installs a restart notifier, and publishes the provider.

The remainder of the file is a large declarative topology, with a notably dense concentration of audio fracmux plumbing compared with older Rockchip CRU files.

## Dependencies
- Linux OF and MMIO helpers.
- Rockchip common clock support from local `clk.h`.
- Clock ID definitions from `dt-bindings/clock/rk3308-cru.h`.
- Shared Rockchip register macros and helper routines for PLL/branch/CPU clock registration.

## Integration points
- Bound through `CLK_OF_DECLARE(rk3308_cru, "rockchip,rk3308-cru", rk3308_clk_init)`.
- Supplies clocks to CPU and DDR paths, VOP, MAC, USB PHY references, WiFi, RTC32K, UARTs, PDM, multiple I2S controllers, SPDIF TX/RX, storage controllers, and general bus/peripheral drivers.
- Uses `RK3308_GRF_SOC_STATUS0` during PLL registration.
- Integrates reset and reboot handling through `rockchip_register_softrst()` and `rockchip_register_restart_notifier()`.

## Risks
- The audio topology is complex, with many interrelated muxes and fracmuxes. A small parent-list or bitfield error can break only one direction of one I2S/SPDIF path, making regressions subtle.
- Because PMU-ish infrastructure clocks and ordinary peripheral clocks live in the same branch array, mistakes in always-on gates such as bus or DDR clocks can have broad fallout.
- The heavy use of similarly named branches increases review risk; copy/paste mistakes are plausible in this style of file.

## Test/build signals
- Build signal: the source must compile with RK3308 dt-bindings and the full Rockchip macro set.
- Probe signal: the `"rockchip,rk3308-cru"` node should publish a provider with the expected large clock namespace.
- Functional signals include CPU frequency transitions, stable RTC32K output selection, working storage timing clocks, and especially correct operation across the many audio interfaces and fractional clock paths.
- Reboot/reset behavior is also directly exercised by the notifier and soft-reset registration in this file.
