# Research: sources/linux/drivers/clk/at91/sam9x7.c

## Purpose
This file is the SoC-specific PMC bootstrap for SAM9X7. It defines a richer multi-PLL topology than SAM9X60, including audio, LVDS, and PLLA-div2 outputs, and uses that topology to build system, peripheral, programmable, and generated clocks for the platform.

## Important APIs/Data Structures
- `enum pll_ids` and `enum pll_type` drive the structured `sam9x7_plls[][3]` description table.
- `sam9x7_plls` describes each PLL stage’s name, parent, layout, type, characteristics, flags, and optional exported PMC slot.
- `sam9x7_gck[]` is a detailed generated-clock description that includes per-clock parent lists, mux-table values, output ranges, and changeable-parent policy.
- `sam9x7_master_layout`, `sam9x7_programmable_layout`, and `sam9x7_pcr_layout` configure the common drivers for this hardware generation.
- `sam9x7_pmc_setup()` is the main early-init routine.

## Control Flow
- The setup path resolves slow-clock and crystal parents, maps the PMC, allocates provider storage, and registers `main_rc_osc`, `main_osc`, and switchable `mainck`.
- It iterates the `sam9x7_plls` matrix, creating each fractional or divider PLL stage with the shared sam9x60-era PLL constructors and saving selected outputs into `pmc_data->chws`.
- It registers master prescaler/divider clocks, a multi-parent `usbck`, two programmable clocks, all system clocks, and all PCR-backed peripheral clocks.
- For generated clocks it dynamically allocates mux tables, prefixes each per-clock parent set with common slow/main/master parents, registers the generated clock, and tracks allocated mux tables in a buffer for cleanup on failure.
- Success publishes the PMC provider; failure frees all temporary mux tables and the `pmc_data` container.

## Dependencies
- `clk-sam9x60-pll.c` for both fractional and divider PLL implementations.
- Common main, master, programmable, system, generated, USB, and peripheral drivers.
- `pmc.h` mux-table helper macros `PMC_INIT_TABLE()` and `PMC_FILL_TABLE()`.
- Device-tree and regmap early-init helpers plus PMC clock indices from `dt-bindings/clock/at91.h`.

## Integration Points
- Extends the newer AT91 clock framework to a more complex PLL topology without changing the generic drivers, showing that this file is mostly topology and policy.
- Generated clocks consume specialized mux tables with hardware CSS values, so this file is the source of truth for SAM9X7 parent-selection semantics.
- Audio, LVDS, and PLLA-div2 outputs introduced here become parents for multiple downstream domains, especially generated clocks.
- The provider exported here is the single DT clock source for the SAM9X7 PMC domain.

## Risks
- This file dynamically allocates one mux table per generated clock; leaks or partial cleanup bugs are possible on error paths.
- The PLL description matrix is compact but subtle: a wrong `eid`, parent name, or layout pointer changes both exported topology and runtime programming.
- Several generated clocks can choose among audio or PLLA-div2 parents; accidental parent ordering changes would alter mux-table interpretation.
- Critical CPU and DDR-related clocks are distributed across the PLL table and peripheral table, so flag regressions may not be obvious.

## Test/Build Signals
- Build signal: successful compilation validates cross-file consistency with the newer PLL constructors and generated-clock APIs.
- Boot signal: `CLK_OF_DECLARE(sam9x7_pmc, "microchip,sam9x7-pmc", ...)` must complete early enough for core consumers like timer and UART blocks.
- Runtime signal: the provider should expose the documented PLL outputs, `usbck`, `masterck_div`, programmable clocks, system clocks, PCR-backed peripherals, and the full generated-clock inventory.
- Failure signal: mux-table allocation failure or any constructor `ERR_PTR()` aborts provider publication and frees accumulated temporary tables.
