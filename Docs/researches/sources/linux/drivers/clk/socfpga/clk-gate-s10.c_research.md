# Research: sources/linux/drivers/clk/socfpga/clk-gate-s10.c

## Purpose
This file provides shared gate-clock constructors for Stratix10, Agilex, and Agilex5-class SoCFPGA platforms. It handles rate division, parent selection with bypass interpretation, debug-clock special cases, and CCF registration for descriptor-driven gate clocks.

## Important APIs/Data Structures
- `socfpga_gate_clk_recalc_rate()` and `socfpga_dbg_clk_recalc_rate()` compute normal and debug-clock output rates.
- `socfpga_gate_get_parent()` and `socfpga_agilex_gate_get_parent()` interpret bypass bits and the extra EMAC boot-clock bypass behavior for Stratix10 versus Agilex register layouts.
- Ops tables `gateclk_ops`, `agilex_gateclk_ops`, and `dbgclk_ops` select the correct parent-resolution logic.
- Constructor functions `s10_register_gate()`, `agilex_register_gate()`, and `agilex5_register_gate()` allocate and register clocks from different descriptor structs.

## Control Flow
Each constructor allocates a `struct socfpga_gate_clk`, maps gate/divider/bypass metadata from the descriptor into live MMIO pointers, enables basic gate callbacks via `clk_gate_ops`, chooses an ops table based on platform family and clock name, and finally registers the `clk_hw`.

Runtime parent selection first checks a bypass register when present; EMAC clocks then apply a second layer of boot-clock override logic using different offset relationships on Stratix10 and Agilex. Rate recalculation divides by fixed divisors or by a power-of-two field from an optional divider register.

## Dependencies
- Shared SoCFPGA descriptor definitions from `stratix10-clk.h` and `clk.h`.
- Linux CCF and MMIO helpers.

## Integration Points
- Consumed by top-level platform drivers such as `clk-agilex.c` and `clk-agilex5.c`.
- Encodes family-specific parent-selection semantics that those top-level drivers do not duplicate.

## Risks
- EMAC parent resolution is subtle and depends on second-level bypass bits at family-specific offsets; mistakes here can route Ethernet clocks to the wrong source.
- The constructors continue to use shared static ops tables with gate callbacks inserted at runtime.
- Debug-clock rate calculation contains special-case logic that is easy to regress because it differs from normal divide-by-power-of-two handling.

## Test/Build Signals
- Constructor callers log registration failure per clock descriptor.
- Practical runtime coverage comes from interconnect, debug, and Ethernet clock consumers on Stratix10/Agilex-class hardware.
