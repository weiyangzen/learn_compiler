# Research: sources/linux/drivers/clk/pistachio/clk-pistachio.c

## Purpose
Describes the Pistachio SoC clock topology using static descriptor arrays and registers four DT clock providers covering the core, periphery, system-gate, and external-input domains.

## Important APIs/Data Structures
- Large descriptor arrays `pistachio_gates[]`, `pistachio_divs[]`, `pistachio_muxes[]`, `pistachio_ffs[]`, and `pistachio_plls[]` define the main core clock tree.
- Additional arrays `pistachio_periph_gates[]`/`divs[]`, `pistachio_sys_gates[]`, and `pistachio_ext_gates[]` define the other providers.
- `pistachio_clk_init()`, `pistachio_clk_periph_init()`, `pistachio_cr_periph_init()`, and `pistachio_cr_top_init()` each allocate a provider, register the relevant descriptors, and export the provider.
- `pistachio_critical_clks_core[]` and `pistachio_critical_clks_sys[]` identify clocks that are force-enabled immediately after registration.
- A special `debug_mux` is registered with `clk_register_mux_table()` because its selector encoding is sparse.

## Control Flow
Each `CLK_OF_DECLARE()` init function maps its own register block through `pistachio_clk_alloc_provider()`, registers clocks from the local descriptor arrays in dependency order, publishes the provider, and optionally force-enables critical clocks. The core provider additionally registers the non-linear debug mux after the regular mux list.

## Dependencies
Depends on the helper layer in `clk.c`, the PLL implementation in `clk-pll.c`, Pistachio DT binding IDs, and OF early-init hooks for four compatible strings.

## Integration Points
Collectively these providers expose nearly all Pistachio clocks: CPU, audio, Wi-Fi, BT, UART, SPI, ENET, SD, watchdog, I2C, counters, and external clock-input gates. Consumers resolve clocks by the indices defined in the binding headers corresponding to each provider.

## Risks
The topology is data-driven and spread across many descriptor arrays, so wrong IDs or parent names can silently wire the wrong subtree. Force-enabling critical clocks hides some bring-up dependencies, which is useful operationally but can mask missing explicit consumer enables during testing.

## Test/Build Signals
Build coverage is `COMMON_CLK_PISTACHIO`. Runtime validation should confirm all four providers register, critical clocks stay enabled, and representative consumers from the core, periphery, and external-input domains resolve the expected clock names and rates.
