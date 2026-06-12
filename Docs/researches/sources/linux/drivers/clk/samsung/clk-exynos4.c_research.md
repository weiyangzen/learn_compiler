# Research: sources/linux/drivers/clk/samsung/clk-exynos4.c

## Purpose
This file is the main Common Clock Framework implementation for the Exynos4 family clock controller, covering shared Exynos4 logic plus SoC-specific branches for Exynos4210, Exynos4212, and Exynos4412. It defines register offsets, PLL descriptions, parent selections, mux/divider/gate tables, CPU clock policies, and the `CLK_OF_DECLARE` entry points that turn the device-tree clock node into a Samsung clock provider.

## Important APIs/data structures
- `enum exynos4_soc` selects the active SoC variant at init time.
- `enum exynos4_plls` indexes the per-SoC PLL arrays used by `samsung_clk_register_pll()`.
- Large register-offset tables such as `exynos4_clk_regs`, `exynos4210_clk_save`, and `exynos4x12_clk_save` drive suspend/resume save logic.
- `PNAME(...)` arrays describe parent clock choices consumed by `MUX()` and related macros.
- `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_gate_clock`, `struct samsung_fixed_rate_clock`, and `struct samsung_fixed_factor_clock` encode the clock tree declaratively.
- `struct samsung_cpu_clock` arrays `exynos4210_cpu_clks`, `exynos4212_cpu_clks`, and `exynos4412_cpu_clks` describe ARM clock switching and divider behavior.
- `struct samsung_cmu_info` instances `cmu_info_exynos4`, `cmu_info_exynos4210`, and `cmu_info_exynos4x12` bundle the per-domain clock tables for `samsung_cmu_register_clocks()`.
- Core helper APIs are `samsung_clk_init()`, `samsung_clk_of_register_fixed_ext()`, `samsung_clk_register_mux()`, `samsung_clk_register_pll()`, `samsung_cmu_register_clocks()`, `samsung_clk_register_cpu()`, `samsung_clk_extended_sleep_init()`, `samsung_clk_sleep_init()`, and `samsung_clk_of_add_provider()`.

## Control flow
`exynos4210_clk_init()`, `exynos4212_clk_init()`, and `exynos4412_clk_init()` are the device-tree entry points and all forward into `exynos4_clk_init(np, soc)`. That common initializer maps the register block with `of_iomap()`, creates the provider context with `samsung_clk_init()`, registers external fixed clocks, then registers the FinPLL path.

From there the flow diverges by SoC. Exynos4210 installs an early mux table before PLL registration and conditionally attaches rate tables based on the runtime input frequency of `CLK_FIN_PLL` and `CLK_MOUT_VPLLSRC`. Exynos4212/4412 use the `exynos4x12_plls` array and similarly attach APLL/EPLL/VPLL rate tables when the external oscillator is 24 MHz.

After PLL registration, the driver registers the shared clock topology through `cmu_info_exynos4`, then overlays either `cmu_info_exynos4210` or `cmu_info_exynos4x12`. The 4x12 path also registers CPU clocks, choosing the 4412 or 4212 divider table. Finally it programs core-down clocking for 4212/4412, sets up suspend save/restore state, exposes the provider with `samsung_clk_of_add_provider()`, and prints measured clock rates for key outputs.

## Dependencies
- Linux clock framework headers: `linux/clk-provider.h`, Samsung local helpers in `clk.h` and `clk-cpu.h`.
- Device-tree interfaces: `dt-bindings/clock/exynos4.h`, `linux/of.h`, `linux/of_address.h`.
- MMIO access through `linux/io.h`.
- SoC boot-time clock registration model through `CLK_OF_DECLARE`.
- External oscillator matching via the `ext_clk_match` table and the `samsung,clock-xxti` compatible.

## Integration points
- Binds to `samsung,exynos4210-clock`, `samsung,exynos4212-clock`, and `samsung,exynos4412-clock` device-tree nodes.
- Exports all declared clock IDs up to `CLKS_NR` for downstream consumers in Exynos4 peripheral drivers.
- Supplies CPU clock definitions consumed by Samsung CPU-clock support in `clk-cpu.h`.
- Coordinates suspend handling through Samsung clock save helpers, including extended source-mask save lists.
- Shares clock IDs with the separate Exynos4412 ISP driver, which relies on `dt-bindings/clock/exynos4.h`.

## Risks
- The file is heavily table-driven; a single wrong parent name, register offset, bit shift, or clock ID can silently misroute large parts of the tree.
- PLL rate tables are only attached when the detected source clocks are 24 MHz, so a board with a different oscillator depends on fallback behavior being correct.
- SoC-specific branching is dense and mixes shared and variant tables; extending one variant can easily regress another if IDs or register lists drift.
- Suspend support depends on complete save lists. Missing registers can yield resume-only failures that are hard to reproduce from static inspection.
- CPU clock divider tables encode frequency-specific policy; mistakes there can break dynamic frequency transitions or idle behavior rather than simple clock enablement.

## Test/build signals
- Compile-time registration is signaled by three `CLK_OF_DECLARE(...)` macros at the end of the file.
- Runtime init success is signaled by the `pr_info()` line printing `sclk_apll`, `sclk_mpll`, `sclk_epll`, `sclk_vpll`, and `arm_clk`.
- The file has no self-tests or assertions; its main verification signals are successful kernel build, DT probe, and stable boot/resume behavior on Exynos4 boards.
- Use of `ARRAY_SIZE()` with the table bundles reduces mismatched length risks during compilation.
