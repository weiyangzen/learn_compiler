# Research: sources/linux/drivers/clk/socfpga/clk-gate.c

## Purpose
This file implements the legacy 32-bit SoCFPGA gate-clock driver used by early Arria/Cyclone-style clock-manager DT nodes. It combines gate control, optional divider handling, and limited parent switching for a few named clocks.

## Important APIs/Data Structures
- `socfpga_clk_get_parent()` and `socfpga_clk_set_parent()` special-case parent mux control for `l4_mp_clk`, `l4_sp_clk`, `sdmmc_clk`, `nand_clk`, `nand_x_clk`, and the implicit QSPI clock.
- `socfpga_clk_get_div()`, `socfpga_clk_recalc_rate()`, and `socfpga_clk_determine_rate()` implement fixed-divider, register-divider, and GPIO debounce divider handling.
- `gateclk_ops` exposes recalc/determine/get_parent/set_parent and is optionally extended with standard gate enable/disable callbacks.
- `socfpga_gate_init()` is the early DT init hook.

## Control Flow
Initialization allocates a `struct socfpga_gate_clk`, duplicates the base ops table so each instance can safely add gate callbacks when `clk-gate` is present, reads optional fixed-divider and divider-register metadata, fills parent names from DT, and registers the clock plus a simple provider.

At runtime, parent selection switches on the registered clock name to read or write specific clock-manager source registers. Rate calculation uses either a fixed divisor, a field-derived divisor, or a GPIO debounce special case where the hardware divider is linear instead of power-of-two encoded.

## Dependencies
- Linux CCF, DT, MMIO, syscon/regmap, and string helpers.
- Shared SoCFPGA definitions and the global `clk_mgr_base_addr` from local `clk.h`.

## Integration Points
- Uses the base address established by the legacy PLL init path in `clk-pll.c`.
- Is declared through `CLK_OF_DECLARE()` in `clk.c` for early DT registration.

## Risks
- The logic is name-based rather than descriptor-based for parent switching, so renaming DT `clock-output-names` can change behavior unexpectedly.
- QSPI handling is implicit in the final `return`/`else` path, which is easy to miss during maintenance.
- The GPIO debounce divider exception is encoded by address-pattern checking, which is brittle.

## Test/Build Signals
- Registration failures log the clock name.
- Runtime signals come from correct mux switching for L4/NAND/SDMMC/QSPI and correct derived rates seen by consumers.
