# Research: sources/linux/drivers/clk/rockchip/clk-rk3399.c

## Purpose
This file implements the RK3399 clock topology for both the main CRU and the PMU CRU. It describes the large multi-domain clock tree, dual CPU cluster clocks, PMU-local clocks, fractional audio/UART/display clocks, reset banks, and provider registration paths for both compatible strings used by RK3399 device trees.

## Important APIs/data structures
- `struct rockchip_pll_rate_table rk3399_pll_rates[]` is the shared PLL operating-point table for RK3399 PLL instances.
- `PNAME(...)` arrays define a large set of parent mux topologies for CRU and PMU domains, including CPU cluster source selection, DDR source selection, audio/display fractional sources, PCIe/USB PHY references, and PMU-local UART/WiFi clocks.
- `struct rockchip_pll_clock rk3399_pll_clks[]` defines main-domain PLLs such as `lpll`, `bpll`, `dpll`, `cpll`, `gpll`, `npll`, `vpll`, and `upll`.
- `struct rockchip_pll_clock rk3399_pmu_pll_clks[]` defines the PMU-domain PLL inventory, notably `ppll`.
- `struct rockchip_cpuclk_reg_data rk3399_cpuclkl_data` and `rk3399_cpuclkb_data` plus their `rockchip_cpuclk_rate_table` arrays encode frequency transitions for the little and big clusters.
- `struct rockchip_clk_branch rk3399_clk_branches[]` models the main CRU branch clocks, while `rk3399_clk_pmu_branches[]` models PMU CRU branches.
- `rk3399_cru_critical_clocks[]` and `rk3399_pmucru_critical_clocks[]` protect fabric, DDR, PMU, and CPU clocks that cannot be safely gated.
- `struct clk_rk3399_inits` plus `clk_rk3399_match_table[]` provide a small dispatch layer that selects `rk3399_clk_init()` or `rk3399_pmu_clk_init()` based on the compatible string.

## Control flow
This file has two init styles at once:
- `CLK_OF_DECLARE(rk3399_cru, ...)` and `CLK_OF_DECLARE(rk3399_cru_pmu, ...)` expose early-init entry points for the main CRU and PMU CRU.
- A built-in platform driver also matches the same compatibles and dispatches through `clk_rk3399_probe()` to the same init helpers.

`rk3399_clk_init()`:
1. Maps CRU registers with `of_iomap()`.
2. Sizes the provider from `rk3399_clk_branches[]`.
3. Registers main-domain PLLs and branch clocks.
4. Registers `armclkl` and `armclkb` with separate parent arrays and rate tables.
5. Protects main critical clocks.
6. Registers 21 soft-reset banks and a restart notifier.
7. Publishes the provider.

`rk3399_pmu_clk_init()`:
1. Maps the PMU CRU register block.
2. Sizes the provider from `rk3399_clk_pmu_branches[]`.
3. Registers PMU PLLs and PMU branches.
4. Protects PMU critical clocks.
5. Registers two PMU reset banks.
6. Publishes the provider.

The probe path is thin: `clk_rk3399_probe()` reads match data, then calls the selected init function.

## Dependencies
- Linux OF, platform, and clock provider infrastructure.
- Rockchip common clock helpers from local `clk.h`.
- RK3399 clock ID bindings from the dt-binding include.
- Secure/GRF-related helper macros such as `SGRF_GATE`, plus common fractional/composite clock macros from the Rockchip clock framework.

## Integration points
- Exposes two OF clock providers: `rockchip,rk3399-cru` and `rockchip,rk3399-pmucru`.
- Integrates CRU and PMU reset domains with the kernel reset-controller framework.
- Installs a restart notifier for the main CRU global reset path.
- Supplies clocks consumed by CPUfreq, DDR, CCI, PCIe, USB, VOP, HDMI/DP, SD/eMMC, GMAC, WiFi, PMU MCU, UART, I2S, SPDIF, watchdog, and test clock blocks.
- The PMU-specific branch tree is important for suspend/resume and always-on logic because it owns clocks that remain relevant when much of the main domain is powered down.

## Risks
- This is the most complex file in the set: it spans two register domains and two CPU clusters, so mistakes can be domain-specific and difficult to localize.
- The file mixes legacy `CLK_OF_DECLARE` setup with a platform-driver dispatch layer. That arrangement works only if duplicate initialization is avoided by broader kernel init ordering and build configuration.
- Some clock behavior depends on GRF/PMUGRF/secure GRF policy outside this file, as noted in comments around CIF inversion and watchdog gating. Integration bugs can therefore come from cross-block register ownership rather than this source alone.
- Critical clock protection is extensive; removing entries risks hangs in memory, interconnect, PMU, or CPU paths.
- Fractional display/audio/UART clocks increase rate-programming complexity and regression surface.

## Test/build signals
- Build signal: successful compilation requires the Rockchip clock macro layer and RK3399 binding IDs to stay in sync with this large branch table.
- Boot/runtime signal: both providers must initialize cleanly for a healthy RK3399 system, especially if PMU-domain clients request clocks before late init.
- Functional signals include CPUfreq on both clusters, suspend/resume behavior, DDR clock stability, VOP pixel clock generation, PCIe/USB reference clocks, PMU watchdog/timer availability, and storage/network bring-up.
- Observable failure signals include boot log errors from CRU/PMU register mapping or provider creation, plus domain-specific peripheral failures when branch definitions are wrong.
