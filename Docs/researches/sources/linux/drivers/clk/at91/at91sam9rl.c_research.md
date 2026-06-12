# Research: sources/linux/drivers/clk/at91/at91sam9rl.c

## Purpose
This file provides the AT91SAM9RL-specific PMC topology. It is a smaller early-init clock description that instantiates the main clock, PLLA, UTMI, master clock stages, programmable outputs, system PCKs, and simple peripheral gates for that SoC family.

## Important APIs/Data Structures
- `sam9rl_mck_characteristics` caps the master clock output at 94 MHz and omits the div-by-3 prescaler path.
- `sam9rl_plla_characteristics`, `sam9rl_plla_outputs`, and `sam9rl_plla_out` define the narrower PLLA operating space for this part.
- `at91sam9rl_systemck[]` and `at91sam9rl_periphck[]` are the static clock inventories exported to Linux.
- `at91sam9rl_pmc_setup()` performs all registration and is bound to `CLK_OF_DECLARE`.

## Control Flow
- The setup routine fetches `slow_clk` and `main_xtal`, maps the PMC registers, and allocates a `pmc_data` table sized through `PMC_PLLACK`.
- It registers `mainck` directly from the external crystal via `at91_clk_register_rm9200_main()`; unlike newer SoCs, there is no RC/external main clock mux built here.
- It creates `pllack`, `utmick`, and the two-stage master clock (`masterck_pres`, `masterck_div`) from slow/main/PLL/UTMI parents.
- It registers `prog0` and `prog1`, then creates PCK system clocks and all peripheral gates sourced from `masterck_div`.
- Finally it publishes the PMC clock provider for downstream consumers.

## Dependencies
- Shared AT91 helper drivers for PLLs, UTMI, master clocks, programmable clocks, system clocks, and peripheral gates.
- DT and regmap infrastructure used by all early PMC setup files.
- `pmc.h` helper macros and `struct pmc_data`.
- Clock IDs from `dt-bindings/clock/at91.h`.

## Integration Points
- The file acts as the SoC adapter layer between AT91SAM9RL hardware numbering and the generic AT91 clock engines.
- Provider lookups route through `of_clk_hw_pmc_get()`, so consumers see a uniform PMC interface despite the older hardware model.
- UTMI and master-clock code are reused unchanged from other AT91 families, with this file only selecting the legal parent sets.
- Peripheral clocks are simple PCER/PCDR-style gates, making this file dependent on the non-PCR path in `clk-peripheral.c`.

## Risks
- Because `mainck` is registered directly from `main_xtal`, this setup assumes the external main oscillator path is already the valid source for frequency probing and downstream PLL programming.
- The peripheral and system tables are sparse ID maps; any wrong ID causes consumers to get a different gate or an empty provider slot.
- There is no special critical-system clock except what the generic boot sequence already keeps active, so missing a required flag would be easy to overlook.
- As with the other early `CLK_OF_DECLARE` setup files, a single constructor failure suppresses the full provider.

## Test/Build Signals
- Build signal: compile-time agreement between the SoC tables and the common AT91 helper prototypes.
- Boot signal: successful `CLK_OF_DECLARE(at91sam9rl_pmc, "atmel,at91sam9rl-pmc", ...)` execution should make clocks available before consumer probe.
- Runtime signal: `mainck`, `pllack`, `masterck_div`, `prog0/1`, system PCKs, and declared peripheral clocks should all be discoverable through the PMC provider.
- Failure signal: if DT parent names or register mapping fail, no provider is installed and all downstream PMC clock lookups fail.
