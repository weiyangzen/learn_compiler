# Research: sources/linux/drivers/clk/tegra/clk-tegra-super-gen4.c

## Purpose
Builds the SoC-level super-clock topology for Tegra generation 4 and 5 style CAR hardware. It registers system clocks (`sclk`, `hclk`, `pclk`), CPU clocks (`cclk_g`, `cclk_lp`), and PLLX/PLLX_OUT0 where appropriate, using parent lists that differ between gen4 and gen5.

## Important APIs/Data Structures
- `enum tegra_super_gen { gen4, gen5 }`.
- `struct tegra_super_gen_info`: bundles per-generation parent arrays and counts.
- Parent tables:
  - `sclk_parents[]` vs `sclk_parents_gen5[]`
  - `cclk_g_parents[]` vs `cclk_g_parents_gen5[]`
  - `cclk_lp_parents[]` vs `cclk_lp_parents_gen5[]`
- `tegra_sclk_init(...)`: registers `sclk_mux` or direct `sclk`, then `hclk` and `pclk`.
- `tegra_super_clk_init(...)`: registers `cclk_g`, `cclk_lp`, invokes `tegra_sclk_init()`, and then creates PLLX and `pll_x_out0`.
- Public entry points:
  - `tegra_super_clk_gen4_init(...)`
  - `tegra_super_clk_gen5_init(...)`

## Control Flow
- `tegra_super_clk_gen4_init()` and `_gen5_init()` select the corresponding `tegra_super_gen_info` and forward into `tegra_super_clk_init()`.
- `tegra_super_clk_init()`:
  - Registers `cclk_g` using `tegra_clk_register_super_mux()`, with `TEGRA210_CPU_CLK` only on gen5.
  - Registers `cclk_lp`, using `TEGRA_DIVIDER_2` on gen4 but not gen5.
  - Calls `tegra_sclk_init()` to build the system clock chain.
  - Registers `pll_x` via `tegra_clk_register_pllxc()` on gen4 or `tegra_clk_register_pllc_tegra210()` on gen5 (when configured).
  - Registers fixed-factor `pll_x_out0` as `pll_x / 2`.
- `tegra_sclk_init()` either creates a distinct `sclk_mux` plus divider `sclk`, or directly registers `sclk` as a super mux if no `sclk_mux` DT slot exists. It then creates gated divider chains for `hclk` and `pclk`.

## Dependencies
- Generic super-clock registration from `clk-super.c`.
- Tegra PLL registration helpers from `clk.h`.
- Linux CCF divider/gate/mux helpers and DT clock lookup.
- `sysrate_lock` protecting `SYSTEM_CLK_RATE` and `SCLK_DIVIDER`.

## Integration Points
- Called from SoC CAR init files such as `clk-tegra114.c` and `clk-tegra124.c` after oscillator, PLL, and peripheral root clocks exist.
- Uses DT clock IDs from `clk-id.h` to populate the SoC clock table.
- Parent names assume earlier registration of roots such as `clk_m`, `pll_p`, `pll_c_out1`, `pll_x`, and `dfllCPU_out`.

## Risks
- Clock topology changes between generations are encoded in static string arrays; incorrect parent ordering would invalidate parent indices expected by lower-level super-clock code.
- If `tegra_clk_sclk_mux` is absent, the file collapses `sclk` and mux into one node, which changes the visible clock topology for consumers/debugging tools.
- PLLX registration is conditional on Kconfig architecture options and DT clock slots; a partial configuration could leave CPU-related parents absent.

## Test/Build Signals
- Boot success of CPU/system buses depends on correct `cclk_*`, `sclk`, `hclk`, and `pclk` registration.
- The code relies on `CLK_IS_CRITICAL` for `sclk`, `hclk`, and `pclk`, so failures tend to surface quickly at runtime.
- Build-time signals are successful compilation against the selected Tegra architecture options.
