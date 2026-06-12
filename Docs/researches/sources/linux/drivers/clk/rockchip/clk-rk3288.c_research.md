# Research: sources/linux/drivers/clk/rockchip/clk-rk3288.c

## Purpose
This file implements the RK3288 family CRU clock driver, covering both RK3288 and RK3288W variants. In addition to the usual PLL/CPU/branch registration, it contains custom suspend, resume, and shutdown handling to preserve critical CRU state across deep sleep and reboot paths.

## Important APIs/data structures
- `rk3288_pll_rates[]`, `rk3288_cpuclk_rates[]`, and `rk3288_cpuclk_data` define the PLL operating points and CPU clock transition rules.
- `rk3288_pll_clks[]` describes the APLL/DPLL/CPLL/GPLL/NPLL set.
- `rk3288_clk_branches[]` is the main CRU branch inventory; `rk3288w_hclkvio_branch[]` and `rk3288_hclkvio_branch[]` provide a small variant-specific delta for the HCLKVIO area.
- `rk3288_critical_clocks[]` lists handoff-critical bus, PMU, OTG, and regulator-related clocks.
- `rk3288_saved_cru_reg_ids[]` and `rk3288_saved_cru_regs[]` define the register snapshot set used around suspend/resume.
- `rk3288_clk_syscore_ops` and `rk3288_clk_syscore` integrate the file with syscore suspend/resume ordering.

## Control flow
`rk3288_common_init(np, soc)` is the main setup routine shared by both variants. It maps the CRU registers into the file-global `rk3288_cru_base`, computes clock-space size from `rk3288_clk_branches[]`, creates the provider, registers PLLs and the common branches, then registers either `rk3288w_hclkvio_branch[]` or `rk3288_hclkvio_branch[]` based on the selected variant. It protects critical clocks, registers `armclk`, installs software-reset support, installs a restart notifier that calls `rk3288_clk_shutdown()`, registers syscore ops, and publishes the provider.

`rk3288_clk_init()` and `rk3288w_clk_init()` are thin wrappers that pass `RK3288_CRU` or `RK3288W_CRU` into the common initializer.

The suspend/resume path is significant. `rk3288_clk_suspend()` snapshots a curated list of CRU registers, force-enables `aclk_dmac1`, and switches non-DDR PLLs into slow mode by writing `0xf3030000` to `RK3288_MODE_CON`. `rk3288_clk_resume()` restores the saved registers in reverse order using hiword writes. `rk3288_clk_shutdown()` also forces the PLL slow-mode write for reboot/shutdown safety.

## Dependencies
- Linux OF and MMIO helpers, plus `syscore_ops` support from `<linux/syscore_ops.h>`.
- Local Rockchip clock definitions and helper functions from `clk.h`.
- Clock IDs from `dt-bindings/clock/rk3288-cru.h`.
- Shared Rockchip restart/reset APIs and register macros.

## Integration points
- Exposed via `CLK_OF_DECLARE(rk3288_cru, "rockchip,rk3288-cru", rk3288_clk_init)` and `CLK_OF_DECLARE(rk3288w_cru, "rockchip,rk3288w-cru", rk3288w_clk_init)`.
- Supplies clocks to CPU, DDR, VIO/display, RGA, VCODEC, USB, OTG, PMU, PWM-regulator, and general bus/peripheral consumers.
- The syscore registration makes this file part of system-wide suspend/resume sequencing, not just ordinary clock-provider registration.
- Reset/restart integration is tighter than in simpler files because the restart notifier delegates to the file-local shutdown helper.

## Risks
- The custom suspend/resume logic is stateful and hardware-specific. The saved-register list, restore ordering, forced DMAC enable, and PLL slow-mode transition are all potential regression points.
- Variant-specific HCLKVIO registration is small but critical; using the wrong table could affect display/video bus wiring while leaving the rest of the driver apparently healthy.
- The global `rk3288_cru_base` and syscore hooks mean lifetime/order bugs would have system-wide impact.

## Test/build signals
- Build signal: the file must compile with syscore support and RK3288-specific dt-binding IDs.
- Boot/probe signal: both RK3288 and RK3288W compatibles should instantiate the provider and expose the correct HCLKVIO variant clocks.
- Power-management signal: suspend/resume must preserve CRU configuration, especially across deep-sleep paths that reset some CRU registers in mask ROM.
- Reboot and shutdown are meaningful checks because the notifier uses the file-local slow-mode helper.
