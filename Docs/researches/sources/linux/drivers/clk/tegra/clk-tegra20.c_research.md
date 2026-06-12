# Research: sources/linux/drivers/clk/tegra/clk-tegra20.c

## Purpose
This file implements the Tegra20 CAR (Clock And Reset) clock tree bring-up for Linux. It defines Tegra20-specific oscillator discovery, PLL registration, super-clock setup, peripheral clock registration, CPU CAR hooks, and the split early-init versus driver-probe sequence used to expose clocks safely during boot.

## Important APIs/Data Structures
- `tegra20_clock_init(struct device_node *np)`: OF-declared early initializer that maps CAR/PMC registers, allocates the clock array via `tegra_clk_init()`, registers early clocks, and installs the OF clock provider.
- `tegra20_car_probe(struct platform_device *pdev)`: second-phase platform-driver probe that registers runtime-PM-sensitive clocks such as `sclk`, applies the init table, and marks the CAR as fully initialized.
- `tegra20_pll_init()`, `tegra20_super_clk_init()`, `tegra20_periph_clk_init()`, `tegra20_audio_clk_init()`, `tegra20_osc_clk_init()`: staged registration helpers for oscillator, PLL, CPU/super, peripheral, and audio-related clocks.
- `struct tegra_clk_pll_freq_table ...[]`: SoC-specific PLL rate tables for PLLC, PLLM, PLLP, PLLA, PLLD, PLLU, and PLLX.
- `struct tegra_periph_init_data tegra_periph_clk_list[]` and `tegra_periph_nodiv_clk_list[]`: declarative peripheral clock definitions consumed by shared Tegra helpers.
- `struct tegra_cpu_car_ops tegra20_cpu_car_ops`: CPU reset/clock-control callbacks exported to shared Tegra power-management code.
- `init_table[]`: post-probe parent/rate/enable defaults applied through `tegra_init_from_table()`.
- `tegra_clk_duplicates[]`: duplicate clkdev lookup entries for multi-consumer clock names.

## Control Flow
- `tegra20_clock_init()` is invoked by `CLK_OF_DECLARE_DRIVER(tegra20, "nvidia,tegra20-car", ...)`.
- It maps CAR and PMC registers, allocates `clks[]`, then registers clocks in a strict order:
  1. `tegra20_osc_clk_init()` determines `clk_m` from `OSC_CTRL` and derives `pll_ref`.
  2. `tegra_fixed_clk_init(tegra20_clks)` registers fixed clocks described in shared tables.
  3. `tegra20_pll_init()` registers major PLLs and fixed-factor/divider outputs.
  4. `tegra20_super_clk_init()` registers `cclk` and `twd`.
  5. `tegra_super_clk_gen4_init()` adds shared generation-4 super clocks.
  6. `tegra20_periph_clk_init()` registers EMC, memory-controller, gate, mux, and divider-backed peripheral clocks.
  7. `tegra20_audio_clk_init()` adds the audio mux/gate/doubler path.
  8. Duplicate clkdev aliases are added and the OF provider is published.
- Client clock lookup is gated by `tegra20_clk_src_onecell_get()`. Only timer/RTC/TWD are available before `tegra20_car_initialized` becomes true; `cdev1`, `cdev2`, `csus`, and `emc` have additional defer rules if their backing drivers or parents are not ready.
- `tegra20_car_probe()` runs later as a built-in platform driver, registers `sclk`, publishes device clock aliases, applies `init_table[]`, and flips `tegra20_car_initialized`.
- CPU suspend/resume helpers save and restore PLLX, CCLK burst policy, divider state, and CSITE source when `CONFIG_PM_SLEEP` is enabled.

## Dependencies
- Shared Tegra clock framework from local headers and helpers: `clk.h`, `clk-id.h`, `tegra_clk_init()`, `tegra_add_of_provider()`, `tegra_init_dup_clks()`, `tegra_init_from_table()`, `tegra_periph_clk_init()`, `tegra_super_clk_gen4_init()`.
- Linux common clock framework APIs such as `clk_register_fixed_rate()`, `clk_register_fixed_factor()`, `clk_register_mux()`, `clk_register_gate()`, and Tegra-specific wrappers like `tegra_clk_register_pll()`.
- Device tree and MMIO services: `of_iomap()`, `of_find_matching_node()`, `readl_relaxed()`, `writel_relaxed()`.
- PMC integration via the Tegra PMC node for PLLE registration and some suspend semantics.
- External EMC implementation hooks through `tegra20_clk_register_emc()` and `tegra20_clk_emc_driver_available()`.

## Integration Points
- Exposes the `"nvidia,tegra20-car"` clock provider to DT clients.
- Supplies `tegra_cpu_car_ops` to generic Tegra CPU/power-control code.
- Registers duplicate clkdev names for USB, OTG, and CPU consumers that bind clocks by legacy names rather than DT IDs.
- Hands EMC creation to the Tegra EMC clock driver and defers clock access until that dependency is usable.
- Uses the shared Tegra peripheral registration layer so later SoC-agnostic code can manage gate/reset banks uniformly.

## Risks
- Oscillator detection is strict: unexpected `OSC_CTRL` values trigger `BUG()`, so malformed bootloader state is fatal.
- Initialization is intentionally split; users requesting non-timer clocks before `tegra20_car_probe()` will see `-EPROBE_DEFER`.
- Several clocks depend on parents created by other subsystems (`cdev1`, `cdev2`, `csus` via pinctrl), making boot ordering visible.
- CPU resume logic assumes saved PLLX state can be restored safely if the CPU complex is not currently sourcing from PLLX.
- A failed CAR or PMC mapping path either returns early or `BUG()`s, so platform DT correctness is mandatory.

## Test/Build Signals
- Build-time registration markers: `CLK_OF_DECLARE_DRIVER(...)` for early OF init and `builtin_platform_driver(tegra20_car_driver)` for the deferred probe phase.
- `#ifdef CONFIG_PM_SLEEP` encloses suspend/resume support, so successful PM-enabled builds cover additional code paths.
- Runtime diagnostics include `pr_err()`, `WARN_ON()`, and deferred-probe returns in `tegra20_clk_src_onecell_get()`.
- The presence of `init_table[]` and duplicate-clk registration indicates expected post-boot sanity comes from successful parent/rate programming rather than standalone unit tests.
