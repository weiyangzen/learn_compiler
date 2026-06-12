# Research: sources/linux/drivers/clk/renesas/rzv2h-cpg.c

## Purpose

This file implements the Renesas RZ/V2H(P) CPG driver. It supports PLLs, PLLDSI plus divider coordination, dynamic and static dividers/muxes, module clocks with bus-MSTOP accounting, reset-controller export, and an always-on PM domain that auto-attaches module clocks unless they are marked no-PM.

## Important APIs/Data Structures

- `struct rzv2h_cpg_priv` owns the MMIO base, spinlock, combined clock array, mutable reset table copy, `mstop_count` reference counters, reset-controller instance, and PLLDSI parameter cache.
- `struct pll_clk`, `struct ddiv_clk`, `struct rzv2h_ff_mod_status_clk`, and `struct rzv2h_plldsi_div_clk` are per-clock wrappers behind custom `clk_ops`.
- `struct rzv2h_pll_dsi_info` caches PLLDSI limits, the best computed PLL/divider parameters, and the requested PLL output rate so divider and PLL callbacks can coordinate one shared search result.
- `struct mod_clock` represents each module clock’s ON/MON coordinates, optional bus-MSTOP mapping, external-parent mux behavior, and no-PM status.
- `rzv2h_get_pll_pars()` and `rzv2h_get_pll_divs_pars()` implement the core search algorithms that iterate legal PLL parameter spaces to approximate requested output rates.
- `rzv2h_mod_clock_mstop_enable()` and `rzv2h_mod_clock_mstop_disable()` keep per-bit atomic counters for bus MSTOP resources shared by multiple module clocks.

## Control Flow

- Probe allocates `rzv2h_cpg_priv`, maps the CPG resource, allocates the combined clock array, allocates and offsets the `mstop_count` array, copies the reset table, and initializes all clock slots to `-ENOENT`.
- Core clock registration runs first. Depending on `enum clk_types`, the driver registers fixed-factor clocks, fixed-factor clocks that mirror module status, PLLs, PLLDSI clocks, dynamic dividers, static muxes, or PLLDSI divider clocks.
- PLLDSI rate requests use a two-stage flow. `rzv2h_cpg_plldsi_div_determine_rate()` can search both divider and PLL parameter space together, cache the result in `pll_dsi_info`, and then drive `req->best_parent_rate`. Later `rzv2h_cpg_plldsi_set_rate()` reprograms the PLL, and `rzv2h_cpg_plldsi_div_set_rate()` programs the chosen divider value.
- Module clock registration builds each clock from the declarative table, marks critical clocks with `CLK_IS_CRITICAL`, and synchronizes bus-MSTOP accounting with clocks that the bootloader may already have turned on.
- Module enable/disable first checks whether the hardware is already in the requested state, then toggles the ON bit and updates bus-MSTOP counters. If a monitor register exists for the module, enable waits until the monitor bit asserts.
- Reset operations write high-word masked reset registers and poll monitor registers until the asserted or deasserted state is visible. DT reset specifiers are translated by searching the copied reset table for matching register/bit pairs.
- Probe completes by registering the OF clock provider, creating the PM domain, and registering the reset controller.

## Dependencies

- Common clock framework for fixed-factor clocks, dividers, muxes, PLL-style custom clocks, and OF provider registration.
- Reset-controller and generic PM-domain frameworks.
- Math helpers (`mul_u64_u32_shr`, `DIV_U64_ROUND_CLOSEST`, `div_s64`) because PLL parameter search is arithmetic-heavy.
- Polling and delay helpers for lock and monitor waits.
- Device-tree match data supplying `struct rzv2h_cpg_info`.

## Integration Points

- Matches DT compatibles for the supported RZ/V2H-family SoCs and consumes their `struct rzv2h_cpg_info`.
- Exposes a two-cell OF clock provider through `rzv2h_cpg_clk_src_twocell_get()`.
- Exposes reset-control services through the copied reset table and `rzv2h_cpg_reset_ops`.
- Builds an always-on PM domain that inspects consumer `clocks` properties and attaches only module clocks not marked `no_pm`.
- Exports `rzv2h_get_pll_pars()` and `rzv2h_get_pll_divs_pars()` under the `RZV2H_CPG` namespace for reuse by related code.

## Risks

- PLL parameter search is computationally dense and assumes the declared limits are correct. Bad limits can produce invalid hardware programming even when the search converges mathematically.
- The `mstop_count` array is intentionally pointer-shifted so that register index 1 maps naturally. That is efficient but fragile; any misuse of the adjusted base pointer can corrupt accounting.
- Module enable-state logic special-cases externally muxed parent clocks by ignoring monitor bits when the external source is selected. A mismatch between mux description and hardware behavior could make enable-state checks inaccurate.
- The reset translator performs a linear search through copied reset descriptors. If the table is incomplete or duplicates entries, DT reset specifiers may resolve incorrectly.

## Test/Build Signals

- Build signal: this driver is registered by `subsys_initcall(rzv2h_cpg_init)` and depends on the matched SoC configs and standard clock/reset/PM frameworks.
- Probe signal: successful bring-up requires MMIO mapping, clock-array allocation, reset-table duplication, OF provider registration, PM-domain creation, and reset-controller registration.
- Runtime signal: module clocks with monitor bits should assert their `CLK_MON` status after enable, and bus-MSTOP bits should clear or set only when the per-bit reference count crosses zero.
- PLLDSI signal: repeated requests for the same rate should reuse cached parameter results, while unsupported rates should fail during the determine-rate phase.
- Reset signal: `assert`, `deassert`, `reset`, and `status` should track the monitor registers for every reset entry copied from the SoC table.
