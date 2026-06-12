# Research: sources/linux/drivers/clk/visconti/clkc.c

## Purpose
This file provides the reusable Visconti gate-clock registration layer and clock-provider allocation helper used by SoC-specific clock controller drivers.

## Important APIs/Data Structures
- `struct visconti_clk_gate` is the runtime gate object defined in `clkc.h`.
- `visconti_gate_clk_is_enabled()`, `enable()`, and `disable()` operate on regmap-backed on/off registers under a spinlock.
- `visconti_clk_register_gate()` creates one gate clock object around a `visconti_clk_gate_table` entry.
- `visconti_clk_register_gates()` bulk-registers gate clocks, creating an intermediate fixed-factor divider clock `<name>_div` for each gate.
- `visconti_init_clk()` allocates a variable-sized `visconti_clk_provider`.

## Control Flow
- SoC-specific code allocates a provider with `visconti_init_clk()`.
- It then calls `visconti_clk_register_gates()` with a table of descriptors and reset metadata.
- For each gate, the helper optionally resolves reset register offsets, registers a fixed-factor divider clock, registers the gate clock using that divider as the parent, and stores the resulting `clk_hw` in `clk_data.hws[]`.

## Dependencies
- Depends on regmap, common clock framework, devm allocation, and the descriptor types from `clkc.h` and `reset.h`.

## Integration Points
- `clkc-tmpv770x.c` is the direct consumer of these helpers.
- The provider object produced here is the data source for `of_clk_hw_onecell_get`.

## Risks
- Reset offsets are looked up and stored in the gate object, but the gate ops themselves do not manipulate reset lines; this can be confusing for maintainers expecting a tighter coupling.
- Fixed-factor divider registration multiplies the number of clock objects and could obscure the original hardware topology.
- Provider entries are stored directly by ID, so duplicate IDs in descriptor tables would silently overwrite earlier entries.

## Test/Build Signals
- Build success requires the Visconti descriptor headers and regmap/common clock infrastructure.
- Runtime signal is successful bulk clock registration by SoC-specific probe code.
