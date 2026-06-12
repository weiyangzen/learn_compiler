# Research: sources/linux/drivers/clk/meson/a1-peripherals.c

## Purpose
This file declares the Amlogic A1 peripherals clock controller as a large regmap/MMIO clock graph. It models clock inputs, 32 KHz generation, system and DSP branch clocks, peripheral functional clocks, and many peripheral bus gates.

## Important APIs/data structures
- The core data type is `struct clk_regmap`, with per-clock payloads such as `clk_regmap_gate_data`, `clk_regmap_mux_data`, `clk_regmap_div_data`, and `meson_clk_dualdiv_data`.
- Reusable parent tables describe encoded source selections for system, DSP, generic, PWM, SPI, USB, SD/eMMC, PSRAM, DMC, and CEC 32 KHz paths.
- `A1_PCLK()` builds many peripheral gates that all derive from the system clock via `MESON_PCLK`.
- `a1_peripherals_hw_clks[]` is the exported clock index table, and `a1_peripherals_clkc_data` wraps it for the generic Meson MMIO probe helper.

## Control flow
- The file is almost entirely declarative: clocks are defined as pipelines of muxes, dividers, and gates that the generic Meson clock registration code will register in dependency order.
- Notable subgraphs are the RTC 32 KHz generator, the dual-branch `sys_a/sys_b/sys` path, mirrored DSPA/DSPB branch selectors, SPI/SPIFC two-stage selection, and special CEC 32 KHz outputs that can choose either a local divider path or the RTC clock.
- Runtime probe is delegated to `meson_clkc_mmio_probe()` through a standard `platform_driver` and OF match entry for `"amlogic,a1-peripherals-clkc"`.

## Dependencies
- Meson regmap clock helpers, dual-divider support, MMIO probe utility support, and DT clock IDs from `amlogic,a1-peripherals-clkc.h`.

## Integration points
- Provides the bulk of the A1 peripheral and bus clock tree to the Common Clock Framework.
- Exposes many clocks expected by other A1 drivers through the indexed `a1_peripherals_hw_clks[]` table.
- Consumes upstream clocks by firmware names such as `"xtal"`, `"fclk_div2"`, `"fclk_div3"`, `"fclk_div5"`, and `"hifi_pll"`.

## Risks
- The graph is large and mostly table-driven, so a single wrong parent table value or register shift can miswire an entire peripheral subtree.
- Several clocks are marked `CLK_IS_CRITICAL` or `CLK_IGNORE_UNUSED`, signaling firmware handoff constraints and potential cleanup debt.
- Many system clocks use read-only mux/divider/gate ops, meaning Linux is expected to honor boot firmware programming rather than own all transitions.

## Test/build signals
- Registered through `module_platform_driver()` and a single OF compatible, so probe on A1 DTs is the main runtime validation path.
- `MODULE_IMPORT_NS("CLK_MESON")` shows dependence on the shared Meson clock namespace.
- There are no file-local tests; correctness is mostly indicated by successful controller probe and downstream peripherals receiving usable clocks.
