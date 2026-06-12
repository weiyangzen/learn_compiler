# Research: sources/linux/drivers/clk/rockchip/clk-rk3568.c

## Purpose
This file implements the Rockchip common clock driver for RK3568 and its PMU clock domain. It defines both the main CRU clock tree and the separate PMUCRU tree, including PLLs, CPU clock scaling tables, fixed-factor clocks, fractional audio/UART clocks, bus/peripheral roots, reset registration, restart handling, and critical-clock protection.

## Important APIs/data structures
`struct rockchip_pll_rate_table rk3568_pll_rates[]` is the shared PLL frequency table for both main and PMU PLLs. It is used by `rk3568_pmu_pll_clks[]` and `rk3568_pll_clks[]`.

There are two PLL descriptor arrays:
- `rk3568_pmu_pll_clks[]` for PMU-domain `ppll` and `hpll`.
- `rk3568_pll_clks[]` for main-domain `apll`, `dpll`, `gpll`, `cpll`, `npll`, and `vpll`.

CPU frequency switching is explicitly modeled. `rk3568_cpuclk_rates[]` maps parent ARM clock rates to divider programming for `sclk`, `aclk`, `atclk`, `gicclk`, `pclk`, and `periphclk`. `rk3568_cpuclk_data` defines where the per-core divider and mux control bits live. These tables are consumed by `rockchip_clk_register_armclk()`.

The driver uses many `PNAME(...)` parent arrays for audio, UART, USB480M, DDR, GMAC, and display/codec paths. These parent lists are important because mux ordering is hardware-defined and several clocks are marked read-only or no-reparent.

The main topology lives in `rk3568_clk_branches[]`; PMU-domain branches live in `rk3568_clk_pmu_branches[]`. Both tables use Rockchip macros like `COMPOSITE`, `COMPOSITE_NOMUX`, `COMPOSITE_FRACMUX`, `MUX`, `MUXGRF`, `GATE`, `FACTOR`, and `MMC`.

Two critical-clock arrays, `rk3568_cru_critical_clocks[]` and `rk3568_pmucru_critical_clocks[]`, capture clocks that must be protected from disablement after registration.

## Control flow
The file has two distinct initialization paths.

`rk3568_pmu_clk_init()` handles `rockchip,rk3568-pmucru`. It maps the PMU CRU registers, creates a provider sized to `CLKPMU_NR_CLKS`, registers PMU PLLs and PMU branches, registers one PMU soft-reset bank, protects PMU critical clocks, and publishes the provider.

`rk3568_clk_init()` handles `rockchip,rk3568-cru`. It maps the main CRU, computes provider size from the maximum clock ID in `rk3568_clk_branches[]`, creates the provider, registers main PLLs, registers the CPU arm clock using `rk3568_cpuclk_data` and `rk3568_cpuclk_rates`, registers all other branches, installs 30 soft-reset banks, registers the global restart notifier, protects critical clocks, and publishes the provider.

The init order in the main path is significant:
1. MMIO map the CRU.
2. Allocate the provider.
3. Register PLLs.
4. Register `armclk` and CPU divider/mux behavior.
5. Register the rest of the branch clocks.
6. Register reset controller support.
7. Register restart handling.
8. Mark critical clocks protected.
9. Add the OF clock provider.

Both paths are exported via `CLK_OF_DECLARE(...)`, and the platform-driver probe uses `of_device_get_match_data()` to dispatch to the matching init callback for `rockchip,rk3568-cru` or `rockchip,rk3568-pmucru`.

Error handling is similar in both paths: failure to map registers aborts immediately; failure to create a provider logs and returns. The main path explicitly `iounmap()`s on provider-init failure, while the PMU path logs and returns without an explicit unmap in that branch.

## Dependencies
This file depends on the Rockchip clock framework in `clk.h`, generic Linux clk/provider and OF/platform infrastructure, and the dt-binding header `dt-bindings/clock/rk3568-cru.h`.

It relies heavily on Rockchip helper APIs:
- `rockchip_clk_init()`
- `rockchip_clk_find_max_clk_id()`
- `rockchip_clk_register_plls()`
- `rockchip_clk_register_armclk()`
- `rockchip_clk_register_branches()`
- `rockchip_register_softrst()`
- `rockchip_register_restart_notifier()`
- `rockchip_clk_protect_critical()`
- `rockchip_clk_of_add_provider()`

The `MUXGRF(CLK_DDR1X, ...)` entry shows a dependency on GRF-backed clock control semantics implemented by shared Rockchip code rather than local MMIO-only registers.

## Integration points
The driver integrates with two device-tree compatibles: `rockchip,rk3568-cru` and `rockchip,rk3568-pmucru`. Together they serve clock consumers across the full SoC and the always-on/PMU domain.

CPU frequency scaling integration is explicit through `rockchip_clk_register_armclk()`. Anything that changes `armclk` on RK3568 depends on the divider tables in this file being correct for core, GIC, peripheral, and debug clock ratios.

Subsystem integration is broad:
- Audio paths use multiple fractional I2S/SPDIF/AUDPWM clocks.
- Storage paths use `MMC` sample/drive clocks for eMMC and SDMMC0/1/2.
- GMAC0/1, USB2/USB3, PCIe, SATA, XPCS, and PHY reference clocks all consume branch definitions here.
- Video and imaging blocks depend on VI, ISP, VICAP, VO, VOP, HDMI/DSI/eDP, RGA, EBC, RKVENC, and RKVDEC clocks.
- PMU consumers use PMU UART0, I2C0, PWM0, GPIO0, USB/MIPI/PCIe PHY refs, Wi-Fi clocking, and PMU PVTM/timer roots.

The critical-clock lists are an integration contract with the common Rockchip framework: after registration, those named clocks must remain enabled because other boot-critical components assume they stay alive.

## Risks
The dual-domain design is the main architectural risk. Main CRU and PMUCRU live in one source file but have separate providers, clock ID spaces, and reset ranges. Cross-domain edits can accidentally break the wrong provider.

CPU clock tables are fragile. Incorrect divider tuples in `rk3568_cpuclk_rates[]` can destabilize the CPU cluster, GIC timing, or peripheral/debug clocks during frequency transitions even if the driver still compiles.

Critical-clock protection depends on string names matching registered clocks exactly. Renaming a clock in the branch tables without updating `rk3568_cru_critical_clocks[]` or `rk3568_pmucru_critical_clocks[]` would silently weaken protection.

The file contains a large number of fractional and parent-propagating clocks. Those are sensitive to rate-change side effects, especially for serial and audio peripherals that can select PLL, fractional, or crystal-derived parents.

There is a small asymmetry in cleanup behavior: the main init path explicitly unmaps on provider-init failure, while the PMU init path does not show the same explicit unmap in that branch. This is a minor early-init resource-management inconsistency, though it may be acceptable in practice for built-in init-time drivers.

## Test/build signals
Compile-time coverage is strong because the file references nearly every Rockchip clock descriptor form: PLLs, ARM clocks, GRF muxes, fracmuxes, MMC sample/drive clocks, soft-reset registration, and critical-clock protection. Successful compilation validates the contract with `clk.h` and the RK3568 clock dt-binding header.

Boot-time runtime signals include the absence of error logs from:
- `could not map cru pmu region`
- `rockchip pmu clk init failed`
- `could not map cru region`
- `rockchip clk init failed`

Behavioral signals inferred from the file include:
- CPU frequency changes exercising `armclk`.
- PMU peripherals functioning before full system bring-up.
- Storage timing correctness through eMMC/SDMMC sample and drive clocks.
- Audio clocks achieving exact-ish sample rates via fracmux paths.
- Ethernet, USB, PCIe, SATA, and display blocks receiving expected reference clocks.

Reset and reboot behavior also serve as integration tests because the file registers both software reset ranges and a restart notifier for the main CRU.
