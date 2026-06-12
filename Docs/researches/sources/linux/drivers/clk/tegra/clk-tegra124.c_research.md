# Research: sources/linux/drivers/clk/tegra/clk-tegra124.c

## Purpose
Defines the Tegra124/Tegra132 CAR clock driver. It provides the SoC PLL tables and parameters, clock metadata tables, SoC-local peripheral setup, init tables for both Tegra124 and Tegra132, EMC integration hooks, DFLL reset control, and the `CLK_OF_DECLARE` entry points that assemble the full clock tree.

## Important APIs/Data Structures
- Global state:
  - `clk_base`, `pmc_base`
  - `osc_freq`, `pll_ref_freq`
  - spinlocks for PLLD, PLLE, PLLRE, PLLU, EMC, and SOR0
- Major tables:
  - `tegra124_input_freq[]`
  - extensive `struct tegra_clk_pll_params` and frequency tables for PLLX/C/C2/C3/C4/M/E/RE/P/A/D/D2/DP/U
  - `tegra124_clks[]`
  - `devclks[]`
  - `tegra124_periph[]`
  - `common_init_table[]`, `tegra124_init_table[]`, `tegra132_init_table[]`
  - `tegra124_audio_plls[]`
- Key helper functions:
  - `tegra124_periph_clk_init()`
  - `tegra124_pll_init()`
  - `tegra124_clock_apply_init_table()`
  - `tegra132_clock_apply_init_table()`
  - `tegra124_132_clock_init_pre()`
  - `tegra124_132_clock_init_post()`
  - `tegra124_clock_init()` / `tegra132_clock_init()`
- EMC integration helpers:
  - `tegra124_clk_src_onecell_get()`
  - `clks[TEGRA124_CLK_EMC] = tegra124_clk_register_emc(...)`

## Control Flow
- `tegra124_132_clock_init_pre()` handles the common early sequence:
  - map CAR and PMC
  - initialize the global clock array with `tegra_clk_init()`
  - register oscillator roots with `tegra_osc_clk_init()`
  - register fixed roots via `tegra_fixed_clk_init()`
  - register PLLs via `tegra124_pll_init()`
  - register SoC-local and common peripherals via `tegra124_periph_clk_init()`
  - register audio clocks with `tegra_audio_clk_init()`
  - force DSIA/DSIB to source from PLLD by clearing `BIT(25)` in `PLLD_BASE`
- `tegra124_132_clock_init_post()` finishes common setup:
  - register super clocks with `tegra_super_clk_gen4_init()`
  - install special reset callbacks
  - register an OF provider that defers `TEGRA124_CLK_EMC` until the EMC driver is ready
  - register the EMC clock with `tegra124_clk_register_emc()`
  - publish legacy `clkdev` aliases and CPU CAR ops
- `tegra124_clock_init()` selects the Tegra124 init table; `tegra132_clock_init()` masks out `cclk_g`, `cclk_lp`, `pll_x`, and `pll_x_out0` from the clock table because Tegra132 moves them into another IP block, then selects the Tegra132 init table.
- `tegra124_pll_init()` registers a broad set of PLLs and outputs, including `pll_c_out1`, `pll_c_ud`, `pll_m_out1`, `pll_m_ud`, USB fixed factors, `pll_d_out0`, `pll_re_out`, `pll_e`, `pll_c4`, `pll_dp`, and `pll_d2_out0`.
- `tegra124_periph_clk_init()` adds local clocks like `xusb_ss_div2`, `dpaux`, `pll_d_dsi_out`, `dsia`, `dsib`, `mc`, `cml0`, and `cml1`, then delegates to the common `tegra_periph_clk_init()`.
- `tegra124_clock_apply_init_table()` and `tegra132_clock_apply_init_table()` apply shared and SoC-specific boot-time rates/enables.

## Dependencies
- Shared Tegra clock modules for oscillator/fixed/peripheral/audio/super/EMC handling.
- OF mappings and DT bindings for Tegra124 CAR and reset IDs.
- EMC callback driver from `clk-tegra124-emc.c`.

## Integration Points
- Registered by:
  - `CLK_OF_DECLARE(tegra124, "nvidia,tegra124-car", tegra124_clock_init)`
  - `CLK_OF_DECLARE(tegra132, "nvidia,tegra132-car", tegra132_clock_init)`
- Uses a custom OF provider getter to defer EMC consumers until the EMC timing driver wires in callbacks.
- Supplies `tegra_cpu_car_ops` and DFLL special reset wiring for the rest of the Tegra platform.

## Risks
- Very order-sensitive initialization across many helper modules and hardware blocks.
- Tegra124 and Tegra132 share most code but diverge in CPU-cluster clock ownership; mistakes in the `present` flags or init-table selection would expose invalid clocks.
- Like the Tegra114 driver, most clock registration return values are stored without strong local recovery, so partial failures may surface later.
- EMC readiness is asynchronous and handled through probe deferral; miscoordination there can stall consumer probes.

## Test/Build Signals
- Explicit diagnostics cover failed CAR/PMC mapping and missing PMC DT node.
- Successful runtime signals include working UART, audio, XUSB, DSI, EMC, and CPU clock registration across both Tegra124 and Tegra132 variants.
- Build-time validation includes successful DT-binding references and linkage against EMC/audio/peripheral shared helpers.
