# Research: sources/linux/drivers/clk/at91/dt-compat.c

## Purpose
This file is the legacy OF compatibility bridge for AT91 clocks. It translates many old standalone clock-node bindings into the modern AT91 clock objects by parsing per-node properties and registering one `clk_hw` provider per compatible string.

## Important APIs/Data Structures
- A large family of `of_*_setup()` functions each targets one legacy binding, such as main oscillators, main clocks, master clocks, peripherals, PLLs, programmable clocks, slow clocks, USB clocks, UTMI clocks, generated clocks, audio PLL clocks, and I2S muxes.
- `dt_pcr_layout` and helper constants like `MASTER_SOURCE_MAX`, `PROG_SOURCE_MAX`, `PERIPHERAL_MAX`, and `GCK_INDEX_DT_AUDIO_PLL` provide policy for property parsing and mux sizing.
- Helper logic around PLL property parsing converts legacy `atmel,pll-*` properties into `struct clk_pll_characteristics` objects suitable for `at91_clk_register_pll()`.
- Every supported binding is attached through `CLK_OF_DECLARE`.

## Control Flow
- Each setup function looks up its parent node or child nodes, converts the containing syscon to a regmap, reads names/ranges/IDs/mux data from OF properties, then constructs the matching AT91 `clk_hw`.
- Simple one-node bindings immediately call `of_clk_add_hw_provider(np, of_clk_hw_simple_get, hw)`.
- Container-style bindings iterate over child nodes, such as generated clocks, programmable clocks, system clocks, or peripherals, and register a provider per child.
- Master and PLL helper paths allocate temporary characteristics or divisor arrays from DT properties, then feed them into the common drivers.
- Because every function is `__init` and registered via `CLK_OF_DECLARE`, these compatibility shims run during early OF clock population rather than as normal platform drivers.

## Dependencies
- Essentially every exported constructor declared in `pmc.h`, because this file is the legacy front door into the AT91 clock subsystem.
- OF property parsing helpers, syscon/regmap lookup, and common clock OF provider helpers.
- AT91 PMC register layouts and old binding property conventions.

## Integration Points
- Provides backward compatibility for boards and DTs that still describe clocks as standalone AT91 clock nodes instead of using the newer consolidated PMC provider model.
- Reuses the same underlying clock objects as the SoC-specific PMC setup files, so old and new binding styles converge on the same runtime implementations.
- Bridges not just PMC regmap-backed clocks but also SFR-backed constructs like the I2S mux and UTMI trim path.

## Risks
- This file has very broad surface area: one wrong property parse or mux-table size assumption can break only a niche legacy binding and go unnoticed in newer systems.
- Many setup functions silently return on parse or regmap failure, which preserves boot robustness but can make missing clocks difficult to diagnose.
- Temporary arrays and dynamically parsed characteristics must match the expectations of the common drivers exactly; otherwise failures appear far from the original property parser.

## Test/Build Signals
- Build signal: the file exercises almost every AT91 clock constructor, so it is a good compile-time integration check for `pmc.h`.
- Boot signal: legacy DTs using any of the declared compatibles should populate their clock providers early through `CLK_OF_DECLARE`.
- Runtime signal: child-node providers such as generated clocks or peripheral clocks should appear individually for each described child.
- Failure signal: absent providers for legacy clock nodes usually mean property parsing or syscon lookup failed inside one of these setup shims.
