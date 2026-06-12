# Research: sources/linux/drivers/clk/samsung/clk-exynos5410.c

## Purpose
This file provides Common Clock Framework support for the Exynos5410 SoC. It describes a relatively compact clock tree centered on a single `struct samsung_cmu_info`, including PLLs, muxes, dividers, and gates for CPU, KFC, FSYS, PERIC, and a few always-used system peripherals.

## Important APIs/data structures
- Register offset macros cover the APLL/CPLL/EPLL/MPLL/BPLL/KPLL blocks and the key source/divider/gate registers.
- `enum exynos5410_plls` indexes the `exynos5410_plls` array.
- Parent arrays such as `apll_p`, `mout_cpu_p`, `mpll_bpll_p`, and `group2_p` define the selectable sources for mux clocks.
- `exynos5410_mux_clks[]` models CPU/KFC muxing and source selection for MMC, USB, UART, PWM, and aclk paths.
- `exynos5410_div_clks[]` defines ARM/KFC dividers and the derived bus, MMC, UART, USB, PWM, and aclk outputs.
- `exynos5410_gate_clks[]` exposes actual consumer clocks for storage, DMA, USB, UART, I2C, USI, TSADC, PWM, RTC, WDT, TMU, and SSS.
- `exynos5410_pll2550x_24mhz_tbl` is a dedicated EPLL rate table for 24 MHz input.
- `struct samsung_pll_clock exynos5410_plls[]` plus `struct samsung_cmu_info cmu` form the full provider description.

## Control flow
`CLK_OF_DECLARE(exynos5410_clk, "samsung,exynos5410-clock", exynos5410_clk_init)` makes `exynos5410_clk_init()` run at DT clock-provider discovery time. The function first obtains the external oscillator with `of_clk_get(np, 0)`. If that input exists and is 24 MHz, it attaches `exynos5410_pll2550x_24mhz_tbl` to the EPLL entry before registration.

The actual registration work is delegated to `samsung_cmu_register_one(np, &cmu)`, which consumes the single `struct samsung_cmu_info` bundle and builds the entire clock provider from the declarative tables. The function then emits a debug message indicating setup completion.

## Dependencies
- DT IDs from `dt-bindings/clock/exynos5410.h`.
- Linux clock headers `linux/clk-provider.h` and `linux/clk.h`.
- Samsung clock core from `clk.h`.
- The DT node must supply an oscillator clock input at index 0 for the 24 MHz EPLL-rate-table selection logic.

## Integration points
- Binds to the `samsung,exynos5410-clock` DT node.
- Exposes the SoC clock namespace up to `CLKS_NR = 512`.
- Supplies critical clocks for MMC, USB, UART, I2C, PWM, watchdog, RTC, and thermal-monitor users.
- Encodes both ARM and KFC source/divider paths, integrating with big.LITTLE-style CPU cluster clocking.

## Risks
- The file relies on string parent names and table ordering, so mistakes in mux/divider declarations can misconfigure consumers without an obvious control-flow clue.
- Only EPLL gets explicit 24 MHz runtime table selection here; other PLLs assume their generic configuration is correct for the board.
- There is no explicit suspend register list in this file, so any power-management preservation depends on generic CMU behavior or hardware defaults.
- `CLKS_NR` is a fixed broad upper bound rather than a last-ID expression, which is simple but less self-checking if IDs evolve.

## Test/build signals
- Build-time wiring is visible in the closing `CLK_OF_DECLARE(...)`.
- Runtime success emits `pr_debug("Exynos5410: clock setup completed.\n")`.
- The use of one `struct samsung_cmu_info` and `samsung_cmu_register_one()` means most integration errors surface as generic Samsung CMU registration failures or downstream peripheral clock lookup issues.
