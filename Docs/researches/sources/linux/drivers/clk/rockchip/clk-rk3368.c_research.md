# Research: sources/linux/drivers/clk/rockchip/clk-rk3368.c

## Purpose
This file models the RK3368 CRU clock topology. It defines SoC PLLs, separate big/little CPU cluster clock programming, bus/peripheral branches, fractional audio and UART clocks, reset banks, and reboot wiring for the RK3368 platform.

## Important APIs/data structures
- `struct rockchip_pll_rate_table rk3368_pll_rates[]` enumerates supported PLL frequencies for the RK3066-style PLL implementation used by this SoC.
- `struct rockchip_pll_clock rk3368_pll_clks[]` defines six PLLs: `apllb`, `aplll`, `dpll`, `cpll`, `gpll`, and `npll`.
- `struct clk_div_table div_ddrphy_t[]` provides the non-linear DDR PHY divider map used by branch definitions.
- `struct rockchip_cpuclk_reg_data rk3368_cpuclkb_data` and `rk3368_cpuclkl_data` describe the control registers for the big and little CPU clusters.
- `struct rockchip_cpuclk_rate_table rk3368_cpuclkb_rates[]` and `rk3368_cpuclkl_rates[]` encode safe divider settings per target CPU frequency for each cluster.
- `PNAME(...)` parent arrays capture diverse mux choices, including PLL mixes, external I2S inputs, USB PHY clocks, MAC external reference, and MMC parents.
- `struct rockchip_clk_branch rk3368_clk_branches[]` is the full branch inventory, covering buses, PMU/always-on domains, GPU/video blocks, storage, network, audio, timers, and serial blocks.
- `rk3368_critical_clocks[]` names clocks that must remain enabled, including board-sensitive PWM and PMU-related clocks.

## Control flow
`rk3368_clk_init()` is registered through `CLK_OF_DECLARE`, so the driver follows the early device-tree init path rather than a standard `probe()`.

The sequence is:
1. Map the CRU register space with `of_iomap()`.
2. Derive the clock count from `rk3368_clk_branches[]` and allocate a provider via `rockchip_clk_init()`.
3. Register PLLs with GRF status support through `RK3368_GRF_SOC_STATUS0`.
4. Register branch clocks.
5. Protect `rk3368_critical_clocks[]`.
6. Register `armclkb` and `armclkl` separately, each with its own mux parents, control registers, and rate table.
7. Register 15 soft-reset banks and a restart notifier.
8. Publish the provider with `rockchip_clk_of_add_provider()`.

The dual `rockchip_clk_register_armclk()` calls are the main RK3368-specific control-flow feature: the file programs independent clocks for the two CPU clusters.

## Dependencies
- Linux clock provider and OF/MMIO infrastructure.
- Local Rockchip helpers from `clk.h`.
- `dt-bindings/clock/rockchip,rk3368-cru-common.h` style IDs exposed through the included binding header.
- GRF status support through `RK3368_GRF_SOC_STATUS0`.

## Integration points
- Provides the CRU clock provider for device-tree clients using `rockchip,rk3368-cru`.
- Supplies reset-controller integration through `rockchip_register_softrst()`.
- Hooks system reboot into CRU global reset through `rockchip_register_restart_notifier()`.
- Encodes clock names used by GPU, display, video codec, USB, MMC, GMAC, UART, I2S, SPDIF, timer, and PMU consumers elsewhere in the kernel.
- The `critical_clocks` list explicitly reflects board integration concerns, notably `pclk_pwm1` powering `vdd_logic` on many boards.

## Risks
- Two CPU cluster tables must stay consistent with hardware limits; a bug can break one cluster while leaving the other apparently healthy.
- Parent arrays include external references and repeated fallback entries; misuse can produce valid-looking but incorrect clock trees.
- Board-specific critical clock assumptions are embedded in the driver. Removing or renaming those clocks would risk hard-to-debug boot or power failures.
- As with other older Rockchip clock drivers, the init path is early and MMIO mapping is manually managed, so failures are reported by `pr_err()` rather than richer device-managed probe diagnostics.
- The branch inventory is broad enough that small mistakes can affect unrelated subsystems such as PMU, display, storage, or networking.

## Test/build signals
- Build signal: the file should compile cleanly as an RK3368 clock provider using the Rockchip common clock framework.
- Runtime signal: successful provider registration is required for both CPU clusters, PMU-related clocks, and common peripheral buses.
- Functional signals include CPUfreq behavior on both clusters, MMC and GMAC stability, audio fractional clock generation, USB operation, and timer availability.
- Direct failure signals in this file are boot-time log messages for MMIO mapping or provider initialization failure; indirect signals are subsystem regressions tied to misdescribed branch clocks.
