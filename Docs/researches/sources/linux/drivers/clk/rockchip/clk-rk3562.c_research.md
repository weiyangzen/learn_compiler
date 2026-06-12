# Research: sources/linux/drivers/clk/rockchip/clk-rk3562.c

## Purpose
This file defines the common clock framework provider for the RK3562 clock/reset unit (CRU). Its job is to describe the SoC's PLLs, clock parents, dividers, gates, fractional clocks, and reset wiring, then register that topology so device tree consumers can request named clocks. The file is data-heavy because most of the driver is a declarative hardware map of CRU, PMU0, and PMU1 clock domains rather than imperative logic.

## Important APIs/data structures
`struct rockchip_pll_rate_table rk3562_pll_rates[]` is the frequency table for the RK3328-style PLL blocks used by APLL/GPLL/VPLL/HPLL/CPLL. It encodes valid PLL output rates and is passed to the Rockchip PLL registration helper.

`struct rockchip_pll_clock rk3562_pll_clks[]` defines six PLL instances: `apll`, `gpll`, `vpll`, `hpll`, `cpll`, and `dpll`. The `PLL(...)` macro binds each logical clock to register ranges such as `RK3562_PLL_CON()`, `RK3562_PMU1_PLL_CON()`, or `RK3562_SUBDDR_PLL_CON()`, plus mode bits and flags like `ROCKCHIP_PLL_ALLOW_POWER_DOWN` and `CLK_IS_CRITICAL`.

`PNAME(...)` arrays define parent lists for muxes. They are central because nearly every composite or mux clock references one of these parent sets, for example `gpll_cpll_p`, `gpll_cpll_hpll_p`, `clk_uart1_p`, or PMU-specific parent sets.

`struct rockchip_clk_branch rk3562_clk_branches[]` is the main topology table. It uses Rockchip clock macros such as `COMPOSITE`, `COMPOSITE_NOMUX`, `COMPOSITE_FRACMUX`, `MUX`, `GATE`, `FACTOR`, `FACTOR_GATE`, and `MMC` to model hundreds of leaf and intermediate clocks across bus, DDR, GPU, NPU, peripheral, video, PMU0, and PMU1 domains.

Standalone `rockchip_clk_branch` objects such as `rk3562_clk_sai0_fracmux`, `rk3562_clk_uart1_fracmux`, and `rk3562_rtc32k_pmu_fracmux` represent fractional mux endpoints that are referenced by `COMPOSITE_FRACMUX` entries in the branch table.

The init/probe side uses `struct rockchip_clk_provider`, `rockchip_clk_find_max_clk_id()`, `rockchip_clk_init()`, `rockchip_clk_register_plls()`, `rockchip_clk_register_branches()`, `rk3562_rst_init()`, `rockchip_register_restart_notifier()`, and `rockchip_clk_of_add_provider()`.

## Control flow
`rk3562_clk_init()` is the effective entry point. It computes the provider size with `rockchip_clk_find_max_clk_id(rk3562_clk_branches, ...) + 1`, maps the CRU registers with `of_iomap()`, allocates a Rockchip clock provider with `rockchip_clk_init()`, then performs registration in a fixed order.

The registration order matters:
1. Register PLLs from `rk3562_pll_clks[]` using `rockchip_clk_register_plls()`.
2. Register all derived clocks from `rk3562_clk_branches[]`.
3. Initialize reset support with `rk3562_rst_init()`.
4. Install a restart notifier targeting `RK3562_GLB_SRST_FST`.
5. Publish the provider via `rockchip_clk_of_add_provider()`.

Error handling is narrow and front-loaded. If the CRU MMIO mapping fails, the function logs and returns. If `rockchip_clk_init()` fails, it logs, unmaps the region, and returns. After provider creation there is no partial unwind path because later registration helpers are treated as setup-time operations.

The file exposes the init path in two ways: `CLK_OF_DECLARE(rk3562_cru, "rockchip,rk3562-cru", rk3562_clk_init)` supports early device-tree-based clock registration, while `clk_rk3562_probe()` and `builtin_platform_driver_probe()` provide a platform-driver path that dispatches through `device_get_match_data()`.

## Dependencies
Kernel dependencies are `linux/clk-provider.h`, OF/platform headers, `linux/module.h`, and `linux/syscore_ops.h`, plus the local Rockchip support header `clk.h`.

Clock IDs and register macros come from `dt-bindings/clock/rockchip,rk3562-cru.h` and helper macros in `clk.h`. The file assumes Rockchip common helpers implement the semantics of the `PLL`, `COMPOSITE`, `COMPOSITE_FRACMUX`, `MMC`, and reset/restart helper macros.

The driver also depends on external reset glue through `rk3562_rst_init()`, which is declared elsewhere, and on the Rockchip restart framework through `rockchip_register_restart_notifier()`.

## Integration points
The primary integration point is the device tree compatible `rockchip,rk3562-cru`. Consumers elsewhere in the kernel obtain clocks from the provider registered by `rockchip_clk_of_add_provider()`.

The branch table shows how this driver feeds many subsystem domains: bus fabric clocks, DDR support clocks, GPU/NPU roots, multimedia clocks for RKVENC/RKVDEC/RGA/ISP/VOP, storage clocks for SDMMC/eMMC/SFC, serial/audio clocks, and PMU-local clocks. The presence of `MMC(...)` entries means SD/eMMC drivers depend on this file for both functional clocks and sample/drive phase controls.

PMU0 and PMU1 clocks are not split into separate source files here; they are part of the same provider and branch table. That means low-power and always-on clocking for RTC, PMU UART0, PMU SPI/PWM, pipe/USB/MIPI PHY references, and PMU GPIO/timer blocks all integrate through this CRU driver.

The PLL registration call uses `RK3562_GRF_SOC_STATUS0`, implying the common Rockchip PLL code consults a GRF status register while managing PLL state or mode synchronization.

## Risks
The file is register-definition heavy, so the main maintenance risk is silent miswiring: an incorrect mux parent order, divider field, gate bit, or clock ID can produce wrong rates without compile-time failure.

There is no explicit critical-clock protection list in this driver. Some clocks are marked `CLK_IS_CRITICAL` inline, but unlike RK3568 the file does not call `rockchip_clk_protect_critical()`. That makes correctness depend on each individual branch flag being accurate.

The probe path simply re-invokes the init function and always returns success after dispatch. If the init helper logs an internal failure after partial work, the probe layer does not propagate detailed status.

Fractional audio/UART clocks and multiple `CLK_SET_RATE_PARENT` muxes increase integration risk because rate changes can propagate back into shared parents. Display clocks such as `DCLK_VOP` and `DCLK_VOP1` additionally use `CLK_SET_RATE_NO_REPARENT`, so incorrect parent selection elsewhere can be difficult to diagnose.

PMU0/PMU1 and main CRU clocks coexist in one branch table, so changes must preserve cross-domain register macro correctness. A typo in a PMU register macro could corrupt always-on or suspend-related clocks.

## Test/build signals
Build signals are mainly compile-time: this file exercises many Rockchip clock macros, so successful compilation confirms struct/macro compatibility with `clk.h` and the RK3562 dt-binding header.

Runtime signals are the success paths in `rk3562_clk_init()`: CRU mapping must succeed, `rockchip_clk_init()` must return a valid provider, and the provider must be published. Boot-time logs would show failures such as `could not map cru region` or `rockchip clk init failed`.

Functional test signals inferred from the topology include:
- UART and audio devices requiring fractional source clocks.
- Storage controllers using `MMC` sample/drive clocks.
- Display/video blocks relying on VOP, ISP, VICAP, RKVENC, and RKVDEC roots.
- PMU-local devices such as RTC, PMU UART0, PMU timers, and PHY reference clocks.

Because the driver registers a restart notifier and reset controller glue, reboot and software-reset behavior are also indirect validation points for this file.
