# Research: sources/linux/drivers/clk/rockchip/clk-rk3588.c

## Purpose
This file implements the RK3588 CRU clock description, including the main PLL inventory, three CPU clock domains, a very large branch clock topology, and a split early/late initialization model required to make critical clocks available early while deferring some gate-link registration until a platform device exists.

## Important APIs and Data Structures
- `struct rockchip_pll_rate_table rk3588_pll_rates[]` defines a broad set of operating points for the RK3588 PLL implementation, covering high-performance CPU rates down to low-frequency fallback values and fractional audio/display-friendly outputs.
- `struct rockchip_cpuclk_rate_table rk3588_cpub0clk_rates[]`, `rk3588_cpub1clk_rates[]`, and `rk3588_cpulclk_rates[]` describe safe transitions for the two big-core clusters and the little-core cluster/DSU domain.
- `struct rockchip_cpuclk_reg_data rk3588_cpub0clk_data`, `rk3588_cpub1clk_data`, and `rk3588_cpulclk_data` define how the common helper writes the per-cluster mux/divider fields, including multi-core register layouts and DSU-related mux state.
- `static struct rockchip_clk_provider *early_ctx` preserves the early-created provider context so late registration can attach more branches to the same provider.
- `struct rockchip_pll_clock rk3588_pll_clks[]` declares nine PLLs: `b0pll`, `b1pll`, `lpll`, `v0pll`, `aupll`, `cpll`, `gpll`, `npll`, and `ppll`.
- `struct rockchip_clk_branch rk3588_early_clk_branches[]` contains the bulk of the clock tree: fixed factors, top-level roots, PMU clocks, audio fracmuxes, peripheral clocks, PHY reference alternates, and many domain-local gates/composites that must exist during early boot.
- `struct rockchip_clk_branch rk3588_clk_branches[]` is a smaller late-registration table composed mainly of `GATE_LINK` clocks that link pre-gated clocks to already-registered roots for subsystems like ISP, USB, NVM, JPEG, VDPU, RKVDEC/RKVENC, VO, AV1, and SDIO.
- Registration uses Rockchip helpers from `clk.h`: `rockchip_clk_find_max_clk_id()`, `rockchip_clk_init_early()`, `rockchip_clk_register_plls()`, `rockchip_clk_register_armclk()`, `rockchip_clk_register_branches()`, `rockchip_clk_register_late_branches()`, `rockchip_clk_finalize()`, `rockchip_clk_of_add_provider()`, and restart/reset helper hooks.

## Control Flow
RK3588 is initialized in two phases.

Early phase:
1. `rk3588_clk_early_init()` is bound through `CLK_OF_DECLARE_DRIVER("rockchip,rk3588-cru", ...)`.
2. It computes the provider size by taking the maximum clock ID across both `rk3588_early_clk_branches[]` and `rk3588_clk_branches[]`.
3. It maps the CRU register window and creates an early provider with `rockchip_clk_init_early()`.
4. It stores that provider in `early_ctx`.
5. It registers all PLLs.
6. It registers three CPU clocks: `armclk_l`, `armclk_b01`, and `armclk_b23`.
7. It registers the early branch table.
8. It publishes the provider immediately so early boot consumers can resolve clocks.

Late phase:
1. A core-initcall registers `clk_rk3588_driver`, a platform driver matching `"rockchip,rk3588-cru"`.
2. `clk_rk3588_probe()` reuses `early_ctx` rather than building a second provider.
3. It registers the late `GATE_LINK` branches with `rockchip_clk_register_late_branches()`.
4. It finalizes the provider through `rockchip_clk_finalize(ctx)`.
5. It calls `rk3588_rst_init(np, ctx->reg_base)` to install reset handling for this CRU.
6. It registers a restart notifier using `RK3588_GLB_SRST_FST`.
7. It removes and re-adds the OF provider so newly added late clocks also receive parent/default configuration.

This split model is the defining control-flow feature of the file.

## Dependencies
- Linux OF/platform/syscore infrastructure from `<linux/clk-provider.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/platform_device.h>`, and `<linux/syscore_ops.h>`.
- RK3588 clock IDs and register constants from `<dt-bindings/clock/rockchip,rk3588-cru.h>`.
- Local Rockchip CRU support from `clk.h`, including the RK3588-specific PLL and branch helper macros.
- Implicit dependency on OF provider lifecycle helpers such as `of_clk_del_provider()` because the file republishes the provider after late registration.

## Integration Points
- Serves the device-tree compatible `"rockchip,rk3588-cru"` and is central to nearly every RK3588 peripheral driver that requests clocks.
- Exposes separate CPU clock domains for little cores and the two big-core clusters, so cpufreq/DVFS interactions depend directly on this file’s rate tables and mux programming.
- Drives clocks for PMU, UART, I2S/SPDIF, USB, NVM, SDIO/eMMC/SFC, ISP, display/video output, encode/decode engines, AV1, PHY reference clocks, timers, watchdogs, and many other subsystems.
- Integrates reset and restart support in the late probe path, which means some platform functionality depends on the platform-driver phase, not just early OF registration.
- The explicit provider re-add after late branch registration is a key integration behavior: it ensures defaults and reparenting also apply to clocks that did not exist in the early phase.

## Risks
- The two-phase initialization model is more fragile than the single-function `CLK_OF_DECLARE` style used by older Rockchip drivers. If `early_ctx` is not established correctly, late probe cannot recover.
- Provider sizing depends on scanning both branch arrays up front. Adding a higher clock ID to one table without preserving that max-ID logic risks out-of-bounds provider indexing.
- CPU clock transitions are spread across three rate tables and three register-description structures; mistakes can break one cluster while leaving the others functional.
- The file is exceptionally table-heavy, with many fracmux-backed audio/UART clocks and subsystem-specific gate links. Small register or parent mistakes can create subsystem-local failures that are difficult to trace.
- The provider is deleted and re-added after late registration. Any sequencing issue here can affect clock default programming or consumers that assume provider stability during probe ordering.

## Test and Build Signals
- Build signal: successful compilation requires the RK3588-specific helper macros, register definitions, and dt-binding IDs to remain synchronized with `clk.h` and `rockchip,rk3588-cru.h`.
- Early boot signal: `rk3588_clk_early_init()` must map the CRU region, initialize the early provider, and publish it without hitting the `pr_err()` failure paths.
- Late probe signal: the platform driver must bind, register late branches, finalize the provider, install reset/restart handling, and successfully republish the OF provider.
- Functional signal: peripherals that live behind `GATE_LINK` clocks, such as late-registered ISP/USB/NVM/video paths, depend on the platform probe completing, not just the early phase.
- Validation signal: CPU cluster clock changes, audio/UART fractional clocks, PHY reference alternates, and restart behavior are high-value runtime checks because they touch the most specialized logic in the file.
