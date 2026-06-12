# Research: sources/linux/drivers/clk/rockchip/clk-rk3228.c

## Purpose
This file defines the RK3228 CRU clock topology for Linux. It covers PLL frequencies, CPU clock transition rules, mux/divider/gate descriptions for the SoC buses and peripherals, and the init routine that registers the clock provider during early OF setup.

## Important APIs/data structures
- `rk3228_pll_rates[]` provides the supported PLL frequencies.
- `rk3228_cpuclk_rates[]` and `rk3228_cpuclk_data` encode CPU-frequency transition programming for `armclk`.
- `PNAME(...)` arrays specify mux parents for DDR, CPU, USB/HDMI PHY sources, multimedia, storage, UART, audio, MAC, and display clocks.
- `rk3228_pll_clks[]` declares the PLL blocks.
- Fracmux helper branches for I2S, SPDIF, and UART support fractional clock composites inside the main branch table.
- `rk3228_clk_branches[]` is the full branch inventory, including MMC sample/drive clocks and multiple always-on bus gates.
- `rk3228_critical_clocks[]` preserves a curated set of clocks such as DDR, NOC, USB PMU, and video/memory paths.

## Control flow
`rk3228_clk_init()` is the single runtime path. It maps the CRU registers, computes the maximum clock ID from `rk3228_clk_branches[]`, allocates the Rockchip provider, registers PLLs and all branch clocks, protects the critical clock list, registers `armclk`, installs software-reset support, installs a restart notifier, and publishes the provider.

The rest of the file is declarative CRU topology. There is no variant split and no local suspend/resume handling in this source.

## Dependencies
- Linux OF and MMIO helpers.
- Local Rockchip clock support from `clk.h`.
- Clock IDs from `dt-bindings/clock/rk3228-cru.h`.
- Shared register and helper macros from the Rockchip clock subsystem.

## Integration points
- Declared through `CLK_OF_DECLARE(rk3228_cru, "rockchip,rk3228-cru", rk3228_clk_init)`.
- Feeds clocks to DDR, VOP/video, RGA, VPU/RKVDEC, HDMI PHY, GMAC, USB, audio, UART, MMC/SDIO/eMMC, and general bus/peripheral consumers.
- Uses `RK3228_GRF_SOC_STATUS0` as the PLL registration status register.
- Wires reset/reboot support through `rockchip_register_softrst()` and `rockchip_register_restart_notifier()`.

## Risks
- The branch inventory is extensive and mixes performance-critical media clocks with always-on infrastructure clocks; subtle register-field mistakes can manifest as peripheral failures far from the CRU code.
- The critical-clock list is unusually broad, which reflects sensitivity in RK3228 handoff and low-level fabric clocks. Omitting one can break resume, boot, or memory/video subsystems.
- Storage timing clocks use dedicated `MMC(...)` declarations, so regressions can show up as tuning or signal-integrity failures rather than obvious probe failures.

## Test/build signals
- Build signal: the file must compile with RK3228-specific dt-binding IDs and shared Rockchip clock macros.
- Probe signal: the `"rockchip,rk3228-cru"` DT node should register a provider with the full exported clock set.
- Runtime signals include functional CPU DVFS, stable DDR/video fabrics, operational MMC sample/drive clocks, and working reboot/reset paths.
