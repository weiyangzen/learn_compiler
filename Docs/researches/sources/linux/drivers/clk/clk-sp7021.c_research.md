# Research: sources/linux/drivers/clk/clk-sp7021.c

## Purpose
This file implements the Sunplus SP7021 SoC clock controller. It registers the SoC’s PLLs and a large set of gate clocks, publishes them as a onecell OF provider, and contains custom rate algorithms for the special PLLA and PLLTV blocks in addition to simpler multiplier-based PLLs.

## Important APIs and data structures
- `struct sp_pll` is the core per-PLL object: `clk_hw`, MMIO register base, lock, divider geometry, powerdown/bypass bits, base rate, and an internal parameter array used by complex PLL types.
- `struct sp_clk_gate_info` describes gate register positions and whether a gate uses the external parent instead of the system PLL parent.
- `plltv_integer_div()` and `plltv_fractional_div()` search valid integer and fractional configurations for PLLTV.
- `plla_round_rate()` and `plla_set_rate()` implement PLLA using a hard-coded table of known-good register images.
- `sp_pll_determine_rate()`, `sp_pll_recalc_rate()`, and `sp_pll_set_rate()` dispatch behavior according to PLL type.
- `sp_pll_register()` wraps clock allocation and registration for both full PLLs and fixed-ratio suboutputs.

## Control flow
- Probe begins in `sp7021_clk_probe()`, which maps three MMIO regions (clock gates, PLLs, and system PLL block), writes default gate-enable masks, allocates a `clk_hw_onecell_data`, and seeds parent descriptors for the external clock and system PLL.
- It registers PLLA, PLLE, PLLE-derived fixed subclocks, PLLF, PLLTV, a divider child `plltv_a`, and the critical system PLL `pllsys`.
- Each regular gate clock is then registered with `devm_clk_hw_register_gate_parent_data()` using either the external parent or the system PLL parent based on `sp_clk_gates[]`.
- `sp_pll_determine_rate()` handles bypass requests, PLLA table lookup, PLLTV integer/fractional search, or simple feedback-divider rounding depending on `div_width`.
- `sp_pll_set_rate()` programs either bypass mode, a PLLA register script, PLLTV’s multi-register format, or a simple feedback divider. It uses hiword-write masks where needed and guards direct writes with a spinlock.
- `sp_pll_enable()` / `sp_pll_disable()` manipulate the hardware powerdown bit; `sp_pll_is_enabled()` reflects the same state back to the CCF.

## Dependencies
- Linux common clock framework and onecell OF provider registration.
- MMIO access, bitfield helpers, and hiword-mask helpers for register updates.
- DT bindings from `dt-bindings/clock/sunplus,sp7021-clkc.h`.

## Integration points
- OF compatible is `sunplus,sp7021-clkc`.
- Consumers access clocks through a onecell provider indexed by the DT binding constants.
- The system PLL is marked `CLK_IS_CRITICAL`, which makes it part of broader SoC bring-up assumptions.

## Risks
- PLLTV and PLLA programming are hardware-specific and partially table-driven; unsupported requested rates are rounded or rejected depending on the path, and mistakes here could destabilize display or media clocks.
- The driver writes a default enable mask to many gate registers at probe time, so incorrect masks could unintentionally power clocks or peripherals early.
- Some subclocks share the same underlying register block as their parent PLLs, so sequencing bugs in enable or rate changes can affect siblings.

## Test/build signals
- Entry point is `module_platform_driver(sp7021_clk_driver)` with an OF device table.
- Probe success requires three MMIO resources and successful registration of every PLL/gate in the onecell array.
- There are no dedicated tests in this file; practical validation is correct OF provider registration and stable derived frequencies from `recalc_rate()` for each PLL flavor.
