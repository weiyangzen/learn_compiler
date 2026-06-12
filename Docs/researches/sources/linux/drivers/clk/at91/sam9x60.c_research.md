# Research: sources/linux/drivers/clk/at91/sam9x60.c

## Purpose
This file describes and bootstraps the consolidated PMC clock tree for Microchip SAM9X60 devices. It defines SoC-specific PLL layouts, programmable/generator layouts, system/peripheral inventories, and then wires them into the generic sam9x60-era clock engines.

## Important APIs/Data Structures
- `plla_characteristics`, `upll_characteristics`, `pll_frac_layout`, and `pll_div_layout` define the newer two-stage fractional/divider PLL behavior.
- `sam9x60_master_layout`, `sam9x60_programmable_layout`, and `sam9x60_pcr_layout` configure the shared master/programmmable/generated/peripheral drivers for this hardware generation.
- `sam9x60_systemck[]`, `sam9x60_periphck[]`, and `sam9x60_gck[]` are the SoC clock inventories that determine provider-visible topology.
- `sam9x60_pmc_setup()` is the early init routine registered through `CLK_OF_DECLARE`.

## Control Flow
- The setup routine resolves `td_slck`, `md_slck`, and `main_xtal`, maps the PMC, allocates a `pmc_data` table, and registers `main_rc_osc`, `main_osc`, and switchable `mainck`.
- It then builds `pllack_fracck` and critical `pllack_divck` for CPU-facing domains, plus `upllck_fracck` and `upllck_divck` for UTMI/USB-related use.
- Master prescaler/divider clocks are registered from slow/main/PLLA parents, followed by a multi-parent `usbck`.
- Two programmable clocks, all system clocks, all PCR-backed peripheral clocks, and all generated clocks are registered from SoC tables.
- On success the provider is published; on any failure the partially built `pmc_data` is freed.

## Dependencies
- Shared PLL engine in `clk-sam9x60-pll.c`.
- Common main, master, programmable, system, generated, USB, and peripheral drivers.
- OF/regmap early-init infrastructure and `pmc_data_allocate()`.
- PMC index constants from `dt-bindings/clock/at91.h`.

## Integration Points
- Uses the newer fractional/divider PLL driver instead of the classic `clk-pll.c`.
- Supplies parents and ranges for both generated clocks and PCR-backed peripheral clocks, making this file the topology source for most SAM9X60 device clocks.
- Marks CPU- and DDR-related clocks as critical through provider metadata rather than ad hoc runtime code.
- The installed PMC provider is the central clock source for downstream SAM9X60 device-tree consumers.

## Risks
- This SoC uses multiple slow-clock roots (`td_slck`, `md_slck`) plus both main RC and crystal sources, so parent ordering mistakes are easy to make and hard to debug later.
- CPU-facing PLL outputs are critical and cannot be disabled; any change to their flags or parent sequencing risks breaking boot immediately.
- The generated-clock parent list is shared across many IDs, so adding or reordering parents would have broad consequences.

## Test/Build Signals
- Build signal: successful compilation confirms consistency between SoC tables and the newer PLL/master/generated helper APIs.
- Boot signal: `CLK_OF_DECLARE(sam9x60_pmc, "microchip,sam9x60-pmc", ...)` must establish clocks before timer and serial consumers probe.
- Runtime signal: provider-visible clocks should include `pllack_divck`, `upllck_divck`, `masterck_div`, `usbck`, the listed system clocks, peripherals, and generated clocks.
- Failure signal: if any early constructor fails, the provider is never added and downstream device-tree clock resolution breaks across the whole SoC.
