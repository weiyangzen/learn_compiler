# Research: sources/linux/drivers/clk/at91/sama7d65.c

## Purpose
This file is the table-driven PMC description for Microchip's SAMA7D65 SoC. It constructs a large multi-domain clock tree spanning fractional PLLs, PLL dividers, master clocks, programmable clocks, system clocks, peripheral clocks, and generated clocks.

## Important APIs/data structures
- `enum pll_ids`, `enum pll_component_id`, and `enum pll_type`: identify the PLL families and whether a descriptor is a fractional core or divider stage.
- `sama7d65_plls[][PLL_COMPID_MAX]`: the central PLL descriptor matrix, including CPU, SYS, DDR, GPU, BAUD, AUDIO, ETH, LVDS, and USB PLL families.
- `sama7d65_mckx[]`: describes master clocks `mck0` through `mck9`, their extra PLL parents, mux tables, exported IDs, and criticality.
- `sama7d65_periphck[]` and `sama7d65_gck[]`: large descriptor tables for peripheral clocks and generated clocks, including parent class, rate range, and reparenting behavior.
- Layout helpers such as `pll_layout_frac`, `pll_layout_divpmc`, `pll_layout_divio`, `programmable_layout`, and `sama7d65_pcr_layout`.
- `sama7d65_pmc_setup()`: the full initialization routine.

## Control flow
Initialization begins by acquiring already-registered `td_slck`, `md_slck`, and `main_xtal` providers, mapping the PMC node to a regmap, and allocating a `pmc_data` plus temporary mux-table storage. The routine registers the main RC oscillator, main oscillator, and `mainck`, then iterates the PLL descriptor matrix to create all fractional PLLs and divider outputs with the correct parent source and flags. It registers `mck0` off the CPU PLL, loops over `mck1` through `mck9` to synthesize mux tables and master-clock instances, registers `usbck`, creates eight programmable clocks, then registers system clocks, all peripheral clocks, and all generated clocks. Each registered clock is stored into `pmc_data` for indexed lookup, and the provider is published with `of_clk_add_hw_provider()`.

## Dependencies
- Shared AT91 PMC helper APIs from `pmc.h`, especially `sam9x60_clk_register_frac_pll()`, `sam9x60_clk_register_div_pll()`, `at91_clk_sama7g5_register_master()`, and generated/peripheral registration helpers.
- Common clock framework, regmap/syscon access, DT clock parent lookup, and slab allocation.
- Clock IDs from `dt-bindings/clock/at91.h`.
- Earlier SCKC and crystal providers that supply `td_slck`, `md_slck`, and `main_xtal`.

## Integration points
- This file is the authoritative PMC provider for the `microchip,sama7d65-pmc` compatible.
- The descriptor tables embed integration policy for rate propagation, critical clocks, and special parent choices such as the USB PLL-backed CAN generated clocks and the dedicated `usbck` system clock.
- Downstream device drivers consume the exported `pmc_data` indices rather than re-deriving the tree.

## Risks
- The file is highly table-driven: a wrong mux-table value, exported ID, or parent component index can silently miswire many consumers.
- Temporary mux-table allocations must stay in sync with the clock creation loops; partial failures rely on the explicit cleanup path.
- Critical domains like CPU, DDR, SYS, LVDS, and USB rely on carefully chosen flags and range data, so small descriptor changes can have board-wide consequences.

## Test/build signals
- Build signal: successful compilation validates that the large descriptor tables still match shared PMC helper signatures and DT binding indices.
- Boot signal: the PMC provider must appear early enough for clocks used by clocksource-capable blocks and core peripherals.
- Functional signal: generated clocks with constrained ranges, such as GMAC, SDMMC, CAN, LCD, DSI, and I3C-related outputs, should resolve to legal parents and rates.
