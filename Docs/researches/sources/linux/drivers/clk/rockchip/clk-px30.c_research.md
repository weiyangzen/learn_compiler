# Research: sources/linux/drivers/clk/rockchip/clk-px30.c

## Purpose
This file describes the PX30 clock tree for Linux's Rockchip clock framework. It defines the main CRU clocks, a separate PMU clock domain, CPU and PLL operating points, and the initialization routines that expose both domains to device tree consumers.

## Important APIs/data structures
- `struct rockchip_pll_rate_table px30_pll_rates[]` enumerates supported PLL output rates used by both the main CRU and the PMU GPLL.
- `struct rockchip_cpuclk_rate_table px30_cpuclk_rates[]` and `struct rockchip_cpuclk_reg_data px30_cpuclk_data` describe legal CPU parent/divider transitions for `armclk`.
- `PNAME(...)` arrays encode mux parent choices for major buses and peripheral clocks, especially audio, UART, storage, display, GMAC, and PMU-only clocks.
- `struct rockchip_pll_clock px30_pll_clks[]` models the main APLL/DPLL/CPLL/NPLL block set; `px30_pmu_pll_clks[]` models the PMU GPLL separately.
- `struct rockchip_clk_branch px30_clk_branches[]` and `px30_clk_pmu_branches[]` are the large branch inventories that define gates, muxes, dividers, fracmuxes, and composite clocks.
- `px30_cru_critical_clocks[]` lists clocks that must not be disabled after registration.
- The implementation relies on Rockchip clock-provider helpers such as `rockchip_clk_init()`, `rockchip_clk_register_plls()`, `rockchip_clk_register_branches()`, `rockchip_clk_register_armclk()`, `rockchip_register_softrst()`, `rockchip_register_restart_notifier()`, and `rockchip_clk_of_add_provider()`.

## Control flow
`px30_clk_init()` is the primary bring-up path for `"rockchip,px30-cru"`. It maps the CRU register block with `of_iomap()`, computes the highest clock ID from `px30_clk_branches`, creates a `rockchip_clk_provider`, registers PLLs and branch clocks, registers the CPU clock using the PX30 CPU table, marks critical clocks as protected, installs software reset support and a restart notifier, then publishes the provider to OF consumers.

`px30_pmu_clk_init()` is a second initialization path for `"rockchip,px30-pmucru"`. It repeats the same provider setup pattern but uses `px30_pmu_pll_clks[]` and `px30_clk_pmu_branches[]`, giving the PMU its own clock namespace and register mapping.

Most of the file is declarative clock topology. The runtime behavior is concentrated in those two init routines; there is no custom suspend/resume logic in this file.

## Dependencies
- Linux OF and MMIO helpers: `of_iomap()`, `iounmap()`, `pr_err()`.
- Rockchip common clock macros and helper types from local `clk.h`.
- Device tree IDs from `dt-bindings/clock/px30-cru.h`.
- Shared common clock framework registration routines from the Rockchip clock subsystem.

## Integration points
- Bound by `CLK_OF_DECLARE(px30_cru, "rockchip,px30-cru", px30_clk_init)` for the main CRU and `CLK_OF_DECLARE(px30_cru_pmu, "rockchip,px30-pmucru", px30_pmu_clk_init)` for the PMU CRU.
- Exposes named clocks consumed by many PX30 peripheral drivers, including UART, MMC/eMMC/SDIO, VOP, I2S, PDM, GMAC, USB, WiFi PMU, GPIO0 PMU, and PMU reference clocks.
- Uses `PX30_GRF_SOC_STATUS0` during PLL registration, so GRF status bits participate in PLL control logic.
- Restart integration is explicit through `rockchip_register_restart_notifier(ctx, PX30_GLB_SRST_FST, NULL)`.

## Risks
- The file is dominated by macro-expanded branch declarations, so a wrong register offset, bitfield width, or parent list silently misroutes clocks at runtime.
- The split main-CRU/PMU-CRU design means cross-domain naming and parent relationships must stay consistent; regressions can strand low-power peripherals or PMU UART0 paths.
- Several parents use placeholders such as `dummy_cpll`; integration depends on those aliases matching broader Rockchip clock-core expectations.
- Critical-clock protection is selective. Missing one handoff-critical bus or UART clock can cause hard-to-debug early boot or suspend/resume failures outside this file.

## Test/build signals
- Build signal: this file must compile against Rockchip clock macros, PX30 register definitions, and `dt-bindings/clock/px30-cru.h`.
- Probe signal: successful boot should instantiate both CRU providers from matching DT nodes and allow peripheral drivers to acquire their named clocks.
- Functional signals include CPU rate switching via `armclk`, working storage sampling/drive clocks, working audio fracmux outputs, and availability of PMU clocks like `clk_uart0_pmu` and `clk_rtc32k_pmu`.
- Restart and soft-reset paths are directly wired here, so reboot and CRU-mediated reset behavior are meaningful runtime verification points.
