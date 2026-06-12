# Research: sources/linux/drivers/clk/at91/sama5d3.c

## Purpose
This file performs early common-clock registration for the AT91 SAMA5D3 PMC block. It translates the SoC's PMC layout into common clock framework objects for the main oscillator path, PLLA, UTMI, master clock, programmable clocks, system clocks, and peripheral clocks.

## Important APIs/data structures
- `struct clk_master_characteristics mck_characteristics`: constrains master clock rates and legal divisors.
- `struct clk_pll_characteristics plla_characteristics`: captures valid PLLA input and output ranges.
- `struct clk_pcr_layout sama5d3_pcr_layout`: describes the peripheral clock register layout used by `at91_clk_register_sam9x5_peripheral()`.
- Static descriptor arrays `sama5d3_systemck[]` and `sama5d3_periphck[]`: encode exported clock names, parent relationships, IDs, ranges, and critical flags.
- `sama5d3_pmc_setup()`: the single setup entry point registered through `CLK_OF_DECLARE()`.

## Control flow
The setup path resolves `slow_clk` and `main_xtal` parents from DT, converts the PMC node into a `regmap`, allocates a `pmc_data` container, and then registers the main RC oscillator, external main oscillator, and `mainck` mux. It then registers PLLA, the post-PLL divider, UTMI, master prescaler and divider, USB and SMD clocks, three programmable clocks, all declared system clocks, and all declared peripheral clocks. Each successful registration is stored into the appropriate `pmc_data` slot so `of_clk_hw_pmc_get` can serve later consumers. Any failure aborts the sequence and frees the top-level PMC allocation.

## Dependencies
- Shared AT91 PMC helpers and layouts from `pmc.h`.
- `linux/clk-provider.h` and the common clock framework.
- `linux/mfd/syscon.h` and `device_node_to_regmap()` for PMC register access.
- `dt-bindings/clock/at91.h` for exported clock indices used by consumers.

## Integration points
- Publishes a clock provider for the SAMA5D3 PMC node through `of_clk_add_hw_provider()`.
- Depends on pre-existing slow clock and crystal clock providers described in DT.
- Exports critical clocks like `ddrck` and `mpddr_clk`, preserving bootloader-enabled DDR-related paths even if Linux never claims them explicitly.

## Risks
- This is an early-init path, so missing DT parents or a bad regmap silently prevent the whole PMC provider from existing.
- Clock ID tables must stay aligned with hardware documentation and DT bindings; an off-by-one error misroutes consumers.
- Several clocks carry critical flags because disabling them would destabilize DDR or other always-needed subsystems.

## Test/build signals
- Build-time signal: successful compilation requires the shared AT91 PMC helper symbols and layouts.
- Boot-time signal: the `atmel,sama5d3-pmc` node should register a provider early enough for timer and peripheral consumers.
- Functional signal: rate setting and parent selection should work for `masterck`, `usbck`, programmable clocks, and the peripheral IDs exported in the binding.
