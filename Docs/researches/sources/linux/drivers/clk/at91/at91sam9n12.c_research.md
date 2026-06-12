# Research: sources/linux/drivers/clk/at91/at91sam9n12.c

## Purpose
This file bootstraps the PMC clock tree for AT91SAM9N12 devices. It describes the SoC-specific PLLA/PLLB capabilities, master clock behavior, system/peripheral inventory, and then wires those descriptions into the common AT91 clock helpers during early DT clock setup.

## Important APIs/Data Structures
- `mck_characteristics` enables `have_div3_pres`, which is relevant to the common master-clock code for SAM9x5-style MCK prescalers.
- `plla_characteristics` and `pllb_characteristics` define two different PLL families used by this SoC.
- `at91sam9n12_pcr_layout` describes the peripheral control register format consumed by sam9x5-style peripheral clocks.
- `at91sam9n12_systemck[]` and `at91sam9n12_periphck[]` enumerate exportable clocks and their PMC IDs.
- `at91sam9n12_pmc_setup()` is the setup routine registered through `CLK_OF_DECLARE`.

## Control Flow
- The function resolves `slow_clk` and `main_xtal` parents, maps the PMC registers, and allocates a `pmc_data` table sized through `PMC_PLLBCK`.
- It registers `main_rc_osc` and `main_osc`, then builds the switchable `mainck` on top of those two sources.
- It constructs `pllack`, `plladivck`, and `pllbck`, then derives `masterck_pres` and `masterck_div` from slow/main/PLL parents.
- USB is registered through the dedicated `at91sam9n12_clk_register_usb()` path, which treats `pllbck` as both parent and enable source.
- The routine finishes by registering two programmable clocks, system clocks, and sam9x5-style peripheral clocks using the PCR layout, then publishes the PMC provider.

## Dependencies
- The generic main, PLL, master, programmable, system, and sam9x5 peripheral clock implementations from neighboring `drivers/clk/at91` files.
- OF helpers, regmap conversion via `device_node_to_regmap()`, and provider exposure via `of_clk_add_hw_provider()`.
- `pmc.h` macros like `nck()` and the `struct pmc_data` allocator.
- AT91 PMC constants from `dt-bindings/clock/at91.h`.

## Integration Points
- Feeds all AT91SAM9N12 DT consumers through `of_clk_hw_pmc_get()` once the provider is installed.
- Uses the sam9x5 peripheral infrastructure, so later rate/enable behavior for per-device clocks is delegated to `clk-peripheral.c`.
- The file’s PLL capability tables directly constrain what the generic PLL code in `clk-pll.c` can choose at runtime.
- Marks `ddrck` critical so Linux preserves the bootloader-selected DDR clock path.

## Risks
- The `pmc_data_allocate(..., 31, 0, 2)` shape assumes peripheral IDs and programmable counts match the declared tables; drift here corrupts provider indexing.
- PLLB is special on this SoC because it also underpins USB enable semantics; a parent mismatch breaks both rate selection and readiness behavior.
- Every peripheral is registered with a zeroed `clk_range`, so this file relies on the generic peripheral code not needing a max-rate cap for those IDs.
- Early-init failures are all-or-nothing because the function only publishes the provider at the end.

## Test/Build Signals
- Build signal: successful compilation confirms the SoC tables remain consistent with PMC enum values and helper signatures.
- Boot signal: the `CLK_OF_DECLARE(... "atmel,at91sam9n12-pmc" ...)` path must succeed before early timer/serial users request clocks.
- Runtime signal: `mainck`, `pllbck`, `usbck`, `masterck_div`, and the enumerated system/peripheral clocks should resolve from the provider.
- Failure signal: missing DT parent names, invalid regmap, or any constructor returning `ERR_PTR()` prevents the entire PMC provider from appearing.
