# Research: sources/linux/drivers/clk/at91/at91sam9g45.c

## Purpose
This file is the early device-tree clock bootstrap for the AT91SAM9G45 PMC block. It builds the SoC-specific clock tree by instantiating the main oscillator, main clock, PLLA, PLLA divider, UTMI, master clock stages, USB clock, programmable clocks, system clocks, and peripheral clocks, then exposes them through the PMC provider.

## Important APIs/Data Structures
- `mck_characteristics`, `plla_characteristics`, `plla_outputs`, `plla_out`, and `plla_icpll` encode the legal master-clock and PLL operating ranges used by the common clock helpers.
- `at91sam9g45_systemck[]` and `at91sam9g45_periphck[]` are the SoC clock inventory tables. They map PMC IDs to exported Linux clock names and parents.
- `struct pmc_data` from `pmc.h` is the central registration table that stores core, system, peripheral, and programmable `clk_hw` objects for later provider lookups.
- `at91sam9g45_pmc_setup()` is the only executable entry point and is wired through `CLK_OF_DECLARE`.

## Control Flow
- The setup path starts by locating `slow_clk` and `main_xtal` in the device-tree `clock-names` list and by converting the PMC node into a `regmap`.
- It allocates `pmc_data` sized for core clocks through `PMC_PLLACK`, all declared system clocks, all declared peripheral clocks, and two programmable clocks.
- It registers the clock tree in dependency order: `main_osc` -> `mainck` -> `pllack` -> `plladivck` -> `utmick` -> master prescaler/divider -> `usbck`.
- It then registers `prog0` and `prog1`, followed by system clocks like `ddrck` and `uhpck`, then all peripheral gate clocks sourced from `masterck_div`.
- On any failure it frees the `pmc_data` container and returns without publishing a provider.

## Dependencies
- Linux common clock framework headers and `clk-provider` registration helpers.
- `device_node_to_regmap()`, OF helpers such as `of_property_match_string()` and `of_clk_get_parent_name()`, and the `CLK_OF_DECLARE` early-init hook.
- Common AT91 clock constructors declared in `pmc.h`, especially `at91_clk_register_*`, `at91sam9x5_clk_register_usb()`, and `of_clk_hw_pmc_get()`.
- `dt-bindings/clock/at91.h` for PMC index constants like `PMC_MAIN`, `PMC_PLLACK`, and `PMC_MCK`.

## Integration Points
- Integrates with the generic AT91 clock drivers by supplying this SoC's valid ranges, parent topology, and peripheral ID tables.
- Exposes a hardware provider via `of_clk_add_hw_provider()`, so DT consumers can request clocks by PMC type/index pairs.
- Marks `ddrck` as `CLK_IS_CRITICAL`, preserving the bootloader-enabled DDR path even if no Linux driver explicitly claims it.
- Uses the sam9x5 USB clock helper even though the rest of the setup is older-style RM9200/9G45, showing cross-file reuse inside the AT91 clock subsystem.

## Risks
- The SoC tables are the contract between DT consumers and the clock provider; a wrong clock ID, parent name, or provider slot silently misroutes clocks.
- Because this path runs very early via `CLK_OF_DECLARE`, failure leaves timer and peripheral consumers without clocks before normal driver probing can recover.
- The master clock lock and characteristics must match hardware semantics. A mismatched divider table or range would produce invalid CPU/bus clock programming.
- `ddrck` and other boot-critical paths depend on the declared critical flags staying accurate.

## Test/Build Signals
- Build signal: this file must compile cleanly against the prototypes and PMC constants in `pmc.h` and `dt-bindings/clock/at91.h`.
- Boot signal: the `CLK_OF_DECLARE(at91sam9g45_pmc, "atmel,at91sam9g45-pmc", ...)` hook must run early enough for timer/TCB consumers.
- Runtime signal: successful registration yields a populated PMC provider where `mainck`, `pllack`, `masterck_div`, system clocks, and peripheral clocks can be resolved from DT.
- Failure signal: missing `slow_clk`/`main_xtal`, regmap lookup failure, or any constructor error aborts provider creation for the whole SoC clock domain.
