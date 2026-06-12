# Research: sources/linux/drivers/clk/rockchip/clk-rk3036.c

## Purpose
This file defines the RK3036 CRU clock tree. It describes PLLs, CPU clock transitions, peripheral and bus branches, and the early initialization sequence that registers the SoC clock provider for device tree users.

## Important APIs/data structures
- `rk3036_pll_rates[]` supplies the PLL frequency table used by the APLL/DPLL/GPLL descriptors.
- `rk3036_cpuclk_rates[]` together with `rk3036_cpuclk_data` describes supported CPU-frequency transitions and the register programming required for `armclk`.
- `PNAME(...)` arrays encode mux parents for CPU, DDR, MMC, audio, UART, MAC, and display clock roots.
- `rk3036_pll_clks[]` declares the SoC's PLL blocks.
- `rk3036_uart*_fracmux`, `rk3036_i2s_fracmux`, and `rk3036_spdif_fracmux` are helper `rockchip_clk_branch` instances reused by composite fractional clock definitions.
- `rk3036_clk_branches[]` is the main branch inventory for bus, peripheral, audio, display, and storage clocks.
- `rk3036_critical_clocks[]` marks clocks the framework must keep enabled.

## Control flow
`rk3036_clk_init()` is the only runtime entry point. It maps the CRU registers, then immediately writes `HIWORD_UPDATE(0x2, 0x3, 10)` to `RK2928_CLKSEL_CON(13)` before provider creation. The comment explains why: it forces `uart_pll_clk` to use GPLL because the other sources are not considered stable enough.

After that pre-configuration step, the function computes the maximum clock ID from `rk3036_clk_branches[]`, initializes the Rockchip provider, registers PLLs, registers the branch inventory, protects critical clocks, registers `armclk`, installs software reset support, registers a restart notifier, and publishes the OF clock provider.

There is no file-local suspend/resume logic; this driver is mainly a declarative topology plus a small boot-time mux fixup.

## Dependencies
- Linux OF, IO, and logging helpers from `<linux/of*.h>` and `<linux/io.h>`.
- Rockchip clock-core macros and helper routines from local `clk.h`.
- Clock IDs from `dt-bindings/clock/rk3036-cru.h`.
- Shared CRU register macros such as `RK2928_CLKSEL_CON()` and `RK2928_SOFTRST_CON()`.

## Integration points
- Bound through `CLK_OF_DECLARE(rk3036_cru, "rockchip,rk3036-cru", rk3036_clk_init)`.
- Provides clocks for RK3036 CPU, DDR, LCDC, MAC, UART, I2S, SPDIF, MMC, and peripheral buses.
- Uses `RK3036_GRF_SOC_STATUS0` when registering PLLs, so GRF state is part of the PLL integration contract.
- Hooks reset and reboot handling through `rockchip_register_softrst()` and `rockchip_register_restart_notifier()`.

## Risks
- The explicit boot-time UART parent override is easy to miss during refactors; removing or changing it could destabilize console or serial-dependent bring-up.
- As with similar Rockchip CRU files, the branch table is large and register-field-heavy, so incorrect macro parameters can compile cleanly but break peripheral timing.
- Critical-clock coverage is minimal and highly curated. Missing `ddrphy` or a bus clock in that list can lead to hangs that appear outside the clock subsystem.

## Test/build signals
- Build signal: the file must compile with RK3036 clock IDs and shared Rockchip clock macros available.
- Boot signal: the DT node `"rockchip,rk3036-cru"` should create a functional clock provider and preserve serial console stability, validating the early UART reparenting write.
- Functional signals include CPU DVFS through `armclk`, stable MMC/audio/display clocks, and working restart/soft-reset behavior.
