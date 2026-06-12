# Research: sources/linux/drivers/clk/sunxi/clk-sun8i-bus-gates.c

## Purpose
Registers the H3/A83T bus gate clocks where a single provider covers several bus domains (`ahb1`, `ahb2`, `apb1`, `apb2`) and each gate bit must be associated with the correct parent domain.

## Important APIs/data structures
- `sun8i_h3_bus_gates_init()`: sole init function used for both compatibles.
- Static parent-name list `{"ahb1", "ahb2", "apb1", "apb2"}`.
- `struct clk_onecell_data`: sparse output array indexed by hardware gate ID.
- `clk_register_gate()`: creates each gate clock with a shared spinlock.

## Control flow
The OF init function maps the gate register region, looks up each required parent by matching `clock-names`, allocates a sparse onecell clock array sized from the last `clock-indices` element, then iterates the `clock-indices` property. For each index it chooses the parent bus by numeric range, computes the register word and bit offset, registers a gate clock, and stores it at the hardware index. Finally it publishes the provider through `of_clk_add_provider()`.

## Dependencies
- OF-only initialization via `CLK_OF_DECLARE`.
- `clock-indices`, `clock-output-names`, and `clock-names` DT properties.
- CCF gate clocks and shared spinlock serialization.

## Integration points
- Compatible strings:
  - `allwinner,sun8i-h3-bus-gates-clk`
  - `allwinner,sun8i-a83t-bus-gates-clk`
- Downstream consumers reference clock IDs equal to hardware gate indices.
- Parent-domain selection is hard-coded by index range, reflecting the SoC clock tree layout.

## Risks
- If a required `clock-names` entry is missing, the function returns early without cleaning up the already-mapped resource.
- Unsupported indices trigger `WARN_ON(true)` and are skipped, yielding partial providers.
- Correctness is tightly coupled to the hard-coded index-to-parent mapping; a future SoC variant with different numbering would need a separate implementation.

## Test/build signals
- Built only through OF clock declaration, not a probeable driver.
- Runtime success is visible as a populated onecell provider with gates attached to the right bus parents.
- No selftests; DT property integrity is the main build/integration signal.
