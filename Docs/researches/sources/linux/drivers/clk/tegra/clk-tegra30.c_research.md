# Research: sources/linux/drivers/clk/tegra/clk-tegra30.c

## Purpose
This file implements Tegra30-specific CAR clock initialization. It registers Tegra30 PLLs, super clocks, peripheral clocks, EMC/memory-controller clocks, audio clock plumbing, and CPU CAR hooks, while splitting early clock-provider registration from a later probe phase that handles clocks depending on runtime PM or driver-core readiness.

## Important APIs/Data Structures
- `tegra30_clock_init(struct device_node *np)`: OF-declared early Tegra30 CAR initializer.
- `tegra30_car_probe(struct platform_device *pdev)`: later platform-driver probe for second-phase clock registration.
- `tegra30_pll_init()`, `tegra30_super_clk_init()`, `tegra30_periph_clk_init()`: SoC-specific registration helpers.
- `struct tegra_clk_pll_freq_table ...[]`: Tegra30 PLL rate tables covering multiple oscillator frequencies.
- `struct tegra_periph_init_data tegra_periph_clk_list[]` and `tegra_periph_nodiv_clk_list[]`: declarative peripheral-clock descriptions used by shared registration helpers.
- `struct tegra_cpu_car_ops tegra30_cpu_car_ops`: CPU reset/clock callbacks.
- `init_table[]`: desired parent/rate/enable post-probe state.
- `tegra_clk_duplicates[]`: duplicate clkdev aliases for legacy consumers.
- Spinlocks `cml_lock`, `pll_d_lock`, `pll_d2_lock`: protect select shared PLL/gate register paths.

## Control Flow
- `tegra30_clock_init()` runs via `CLK_OF_DECLARE_DRIVER(tegra30, "nvidia,tegra30-car", ...)`.
- It maps CAR and PMC registers, allocates `clks[]`, initializes oscillator clocks through shared `tegra_osc_clk_init()`, then performs:
  1. fixed-clock registration,
  2. `tegra30_pll_init()` for PLL outputs that are safe to register early,
  3. `tegra30_super_clk_init()` for CPU/super-clock paths,
  4. `tegra30_periph_clk_init()` for peripheral clocks including EMC and MC,
  5. `tegra_audio_clk_init()` for audio PLL consumers,
  6. duplicate clkdev alias registration and OF provider publication.
- As in Tegra20, `tegra30_clk_src_onecell_get()` defers most clock access until the CAR driver finishes probing; EMC requests are additionally deferred until the external EMC driver reports availability.
- `tegra30_car_probe()` completes phase two:
  1. registers PLLC, PLLE, and PLLM,
  2. registers critical `sclk`,
  3. publishes device clkdev aliases,
  4. applies `init_table[]`,
  5. marks `tegra30_car_initialized`.
- CPU power-management support saves/restores PLLX, burst policy, divider state, and CSITE source under `CONFIG_PM_SLEEP`.
- `tegra30_car_init()` registers the platform driver at `postcore_initcall` time so the CAR driver is available before the memory-controller driver that does not tolerate deferred probing.

## Dependencies
- Shared Tegra helpers: `tegra_clk_init()`, `tegra_add_of_provider()`, `tegra_init_dup_clks()`, `tegra_init_from_table()`, `tegra_super_clk_gen4_init()`, `tegra_periph_clk_init()`, `tegra_audio_clk_init()`.
- Shared Tegra20 EMC implementation through `tegra20_clk_register_emc()` and `tegra20_clk_emc_driver_available()`.
- Linux CCF APIs, DT mapping, PMC services, and Tegra PMC power queries via `tegra_pmc_cpu_is_powered()`.

## Integration Points
- Publishes the `"nvidia,tegra30-car"` clock provider for DT clients.
- Reuses generic Tegra peripheral and audio initialization helpers but supplies Tegra30-specific rate tables, parents, and init defaults.
- Integrates with the Tegra PMC for CPU rail-off checks and PLLE/PLL registration details.
- Provides duplicate clkdev aliases for USB, AES/AVP, SATA CML, and related legacy driver bindings.
- Uses the external EMC driver gate as part of clock-provider availability, coupling clock exposure to memory-clock support.

## Risks
- Early and late initialization are intentionally split; consumers that assume a fully initialized tree before probe completion will encounter deferred probes.
- Several clock paths are protected only by local spinlocks around direct register access, so correctness depends on all relevant writers honoring the same locking.
- CPU suspend/resume logic depends on both CAR state and PMC CPU power reporting being coherent.
- The file mixes generic shared helpers with SoC-specific clocks, so subtle parent-name mismatches or incorrect init-table assumptions can surface only at runtime.

## Test/Build Signals
- Early initialization is wired through `CLK_OF_DECLARE_DRIVER(...)`; the second phase is forced early in boot with `postcore_initcall(tegra30_car_init)`.
- `CONFIG_PM_SLEEP` gates CPU suspend/resume handling.
- Runtime diagnostics include `pr_err()`, `BUG()`, and deferred-probe logic in `tegra30_clk_src_onecell_get()`.
- `init_table[]` plus `tegra_init_from_table()` provide the main runtime sanity path; there are no standalone tests in the file.
