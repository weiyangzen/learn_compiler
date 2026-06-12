# Research: sources/linux/drivers/clk/tegra/clk-tegra-periph.c

## Purpose
Acts as the large data-driven registry for Tegra peripheral clocks. It defines parent-name tables, mux-selector tables, per-peripheral initialization metadata, and helper routines that register PLLP outputs, mux/divider/gate-based peripheral clocks, and selected fixed peripheral clocks across many Tegra SoCs.

## Important APIs/Data Structures
- Large parent-name arrays and optional selector-index arrays such as `mux_pllp_pllc_pllm_clkm[]`, `mux_pllp_clkm_idx[]`, `mux_dmic1[]`, etc. These encode the allowable sources for hundreds of peripheral clocks.
- `struct tegra_periph_init_data periph_clks[]`: main table for mux/divider/gate style clocks registered through `tegra_clk_register_periph_data()`.
- `struct tegra_periph_init_data gate_clks[]`: pure gate clocks registered with `tegra_clk_register_periph_gate()`.
- `struct tegra_periph_init_data div_clks[]`: standalone divider clocks registered with `tegra_clk_register_divider()`.
- `struct pll_out_data pllp_out_clks[]`: metadata for `pll_p_out1` through `pll_p_out5`, including divider shifts, reset bits, and per-output locks.
- Helper functions:
  - `periph_clk_init()`
  - `gate_clk_init()`
  - `div_clk_init()`
  - `init_pllp()`
  - `tegra_periph_clk_init()`

## Control Flow
- `init_pllp()` registers `pll_p`, then iterates `pllp_out_clks[]` to build `pll_p_outN_div` plus `pll_p_outN` clock pairs. It also conditionally registers special gates `pll_p_out_hsio` and `pll_p_out_xusb`, and handles the Tegra210-specific `pll_p_out_cpu` branching arrangement.
- `periph_clk_init()` iterates `periph_clks[]`, resolves each peripheral gate register bank via `get_reg_bank()`, writes it into the init metadata, and registers the clock using `tegra_clk_register_periph_data()`.
- `gate_clk_init()` iterates `gate_clks[]` and creates direct peripheral gates with `tegra_clk_register_periph_gate()`.
- `div_clk_init()` iterates `div_clks[]` and creates raw divider clocks with `tegra_clk_register_divider()`.
- `tegra_periph_clk_init()` is the public entry point and simply sequences `init_pllp()`, `periph_clk_init()`, `gate_clk_init()`, and `div_clk_init()`.

## Dependencies
- Heavy dependence on Tegra clock internals from `clk.h` and `clk-id.h`, especially registration helpers, refcount arrays, and macro-generated `struct tegra_periph_init_data` initializers.
- Linux CCF registration for muxes, gates, fixed/divider clocks, and `clkdev` aliases.
- SoC-specific callers supply `clk_base`, `pmc_base`, a DT clock lookup array, and PLLP parameter structures.

## Integration Points
- Reused by SoC-specific CAR init files such as `clk-tegra114.c` and `clk-tegra124.c`, which call `tegra_periph_clk_init()` after their SoC-local clocks are registered.
- Supplies the common registration path for clocks consumed by audio, display, XUSB, SATA, SDMMC, UART, SPI, I2C, security engines, and many other blocks.
- Depends on numerous parents (`pll_p`, `pll_c*`, `pll_m*`, `pll_a*`, `clk_m`, `clk_32k`, sync clocks, etc.) already existing in the same overall CAR initialization order.

## Risks
- The file’s behavior is table-driven; incorrect parent arrays, selector-index tables, or macro parameters produce wrong hardware encodings with little local validation.
- Many registrations are conditional on `tegra_lookup_dt_id()` returning a slot, so SoC clock tables can silently omit expected clocks.
- Register-bank lookup failures in `periph_clk_init()` are skipped rather than fatal, which may hide mis-specified clock numbers.
- PLLP CPU/XUSB/HSIO special handling is intertwined with platform assumptions; using the helper outside the expected SoC topologies would be risky.

## Test/Build Signals
- Build-time validation mainly comes from successful macro expansion and linkage against shared Tegra clock helpers.
- Runtime confidence comes from broad system boot coverage: serial, storage, XUSB, display, and multimedia clocks all depend on this file’s tables.
- The file itself emits little diagnostics; missing or incorrect clocks are more likely to surface as subsystem probe failures than explicit clock-driver errors.
