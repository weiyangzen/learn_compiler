# Research: sources/linux/drivers/clk/tegra/clk-tegra114.c

## Purpose
Defines the Tegra114 CAR clock driver: PLL parameter tables, root/peripheral/dev clock metadata, SoC-specific peripheral extras, CPU reset/suspend helpers, init tables, DFLL reset wiring, and the `CLK_OF_DECLARE` entry point that assembles the complete Tegra114 clock tree.

## Important APIs/Data Structures
- Global state:
  - `clk_base`, `pmc_base`
  - `osc_freq`, `pll_ref_freq`
  - spinlocks for PLLD, PLLD2, PLLU, PLLRE, and EMC
- Large SoC tables:
  - `tegra114_input_freq[]`
  - multiple `struct tegra_clk_pll_params` and frequency tables for PLLC/C2/C3/M/P/A/D/D2/U/X/E/RE
  - `tegra114_clks[]` describing DT-visible clocks
  - `devclks[]` for legacy `clkdev` aliases
  - `tegra114_audio_plls[]`
  - `init_table[]` for boot-time parent/rate/enable programming
- Key init helpers:
  - `tegra114_fixed_clk_init()`
  - `tegra114_pll_init()`
  - `tegra114_periph_clk_init()`
  - `tegra114_clock_apply_init_table()`
  - `tegra114_clock_init()`
- CPU/reset helpers:
  - `tegra114_cpu_car_ops`
  - CPU trimmer exports
  - `tegra114_reset_assert()/deassert()` for `TEGRA114_RST_DFLL_DVCO`

## Control Flow
- `tegra114_clock_init()` is the top-level OF entry point:
  - maps CAR and PMC registers from DT
  - initializes the Tegra clock table with `tegra_clk_init()`
  - calls `tegra_osc_clk_init()` to create oscillator roots and return `osc_freq`/`pll_ref_freq`
  - registers `clk_32k` via `tegra114_fixed_clk_init()`
  - registers PLLs and their derived outputs via `tegra114_pll_init()`
  - adds SoC-local peripheral clocks via `tegra114_periph_clk_init()`
  - invokes shared `tegra_audio_clk_init()` and `tegra_super_clk_gen4_init()`
  - installs DFLL special reset hooks, OF provider, and `clkdev` aliases
  - assigns `tegra_clk_apply_init_table` and `tegra_cpu_car_ops`
- `tegra114_pll_init()` creates the main PLL set and selected derived outputs, including `pll_c_out1`, `pll_m_out1`, fixed-factor `pll_m_ud`, `pll_u_480M/60M/48M/12M`, `pll_d_out0`, `pll_d2_out0`, `pll_re_out`, and `pll_e_out0`.
- `tegra114_periph_clk_init()` adds a handful of Tegra114-specific clocks (`xusb_ss_div2`, `dsia_mux`, `dsib_mux`, `dsia`, `dsib`, `csus`, `mc`, `mipi-cal`, `vi_sensor`) and then delegates the common bulk registration to `tegra_periph_clk_init()`.
- `tegra114_clock_apply_init_table()` applies `init_table[]`, which seeds UART, audio, host1x, DFLL, display, GPU, XUSB, sync, and PWM clocks with early boot settings.
- CPU suspend/resume helpers save and restore csite and CCLKG burst-policy registers under `CONFIG_PM_SLEEP`.
- CPU trimmer exports program `CPU_FINETRIM_*` registers for voltage-dependent propagation delays.
- DFLL reset handlers manipulate `RST_DFLL_DVCO` with a CAR barrier readback.

## Dependencies
- Shared Tegra helpers from `clk.h`, `clk-id.h`, `linux/clk/tegra.h`, and common registration modules such as `clk-tegra-fixed.c`, `clk-tegra-audio.c`, `clk-tegra-periph.c`, and `clk-tegra-super-gen4.c`.
- DT bindings for Tegra114 clock/reset IDs.
- OF helpers for register mapping and provider registration.

## Integration Points
- Registered through `CLK_OF_DECLARE(tegra114, "nvidia,tegra114-car", tegra114_clock_init)`.
- Supplies `tegra_cpu_car_ops` to CPU/reset management code and `tegra_init_special_resets()` for the DFLL DVCO reset line.
- Calls into shared audio/peripheral/super-clock initializers and exposes many legacy aliases through `tegra_register_devclks()`.

## Risks
- Initialization is highly order-sensitive; oscillator roots and `pll_ref_freq` must exist before PLLRE and other PLL registration.
- Most registration paths store returned clock pointers without local error checking, so partial failures may surface later during consumer probe.
- The init table encodes behavioral assumptions such as keeping `dfll_soc/dfll_ref` enabled to avoid breaking I2C5.
- CPU trimmer routines directly program hardware timing knobs with minimal validation.

## Test/Build Signals
- Build signals include successful compilation of large PLL tables and DT binding references.
- Runtime signals include successful early serial clocks, audio clocks, XUSB sources, and CPU reset handling during boot/suspend.
- The file emits explicit errors for failed CAR/PMC mapping and missing PMC DT node, plus `WARN_ON()` on critical setup failures.
