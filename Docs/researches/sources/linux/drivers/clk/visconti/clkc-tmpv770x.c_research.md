# Research: sources/linux/drivers/clk/visconti/clkc-tmpv770x.c

## Purpose
This file describes and registers the TMPV770x peripheral clock tree and reset lines on top of the generic Visconti clock and reset helpers.

## Important APIs/Data Structures
- `fixed_clk_tables[]` describes fixed-factor derivatives from PLL outputs and reference oscillators.
- `clk_gate_tables[]`, `pietherpll_clk_gate_tables[]`, and `pidnnpll_clk_gate_tables[]` describe gate clocks, their register bits, divisors, and associated reset IDs.
- `clk_reset_data[]` maps reset IDs to assert/deassert register offsets and bit positions.
- `visconti_clk_probe()` creates the shared provider, registers the reset controller, adds fixed clocks, registers gate groups, and publishes an OF one-cell provider.

## Control Flow
- Probe obtains a regmap from the node via `syscon_node_to_regmap()`.
- It allocates a `visconti_clk_provider`, registers resets first, then fills `clk_data.hws[]` with fixed-factor clocks and the gate clocks from each table.
- If all registrations succeed, it exports the one-cell clock provider for the node.

## Dependencies
- Depends on the generic Visconti gate helper, reset helper, syscon/regmap, and DT binding enums for TMPV770x clocks/resets.

## Integration Points
- Supplies the concrete TMPV770x IDs consumed by DT clients.
- Couples gate clocks to reset metadata so the same SoC description can drive both frameworks.

## Risks
- Large static tables are easy to drift from hardware documentation.
- Some entries are annotated with comments like `FIX!!` or have commented-out flags, which signals unresolved modeling decisions.
- Probe aborts on the first registration failure, leaving no partial recovery path.

## Test/Build Signals
- Build success requires TMPV770x DT binding headers and the generic Visconti objects.
- Runtime signals are successful reset-controller registration and a functioning one-cell clock provider for the `toshiba,tmpv7708-pismu` node.
