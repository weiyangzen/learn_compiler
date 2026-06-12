# Research: sources/linux/drivers/clk/ti/composite.c

## Purpose
This file assembles TI composite clocks from separately declared component clocks. It acts as a small registry and deferred linker: mux, divider, and gate components register themselves first, then composite clock nodes collect them and register a single CCF composite clock once all components are available.

## Important APIs/data structures
- `struct component_clk`: temporary registry record for one component node, its type, parents, and `clk_hw`.
- `component_clks`: global list of components waiting to be consumed.
- `struct clk_hw_omap_comp`: temporary composite assembly object holding referenced component nodes and resolved component pointers.
- `_register_composite()`: core deferred assembly routine.
- `of_ti_composite_clk_setup()`: `CLK_OF_DECLARE` entry for `"ti,composite-clock"`.
- `ti_clk_add_component()`: exported component-registration API used by gate/divider/mux setup files.
- `ti_composite_divider_ops` and `ti_composite_gate_ops`: minimal ops wrappers passed to `clk_register_composite()`.

## Control flow
Component nodes are set up first by other files, which call `ti_clk_add_component()` to push their metadata into `component_clks`.

When a composite clock node is encountered, `of_ti_composite_clk_setup()` stores phandled component nodes and calls `_register_composite()`. That function tries to resolve every component from the global list. If any are missing, it defers via `ti_clk_retry_init()`.

Once all components exist, `_register_composite()` picks parent names from the highest-priority available component, registers a CCF composite clock using mux/divider/gate sub-objects, adds an alias, publishes an OF provider, then removes and frees the consumed temporary component entries.

## Dependencies
- `mux.c`, `divider.c`, and `gate.c` for component producers and operational ops.
- `clk.c` for retry logic, alias creation, and naming helpers.
- OF phandle parsing to locate component nodes.

## Integration points
- Composite gate/divider/mux compatible strings in other TI files rely on `ti_clk_add_component()`.
- Deferred retry integration is important because component registration order is not guaranteed by DT walk order.

## Risks
- Component entries are single-consumer objects; duplicate component types for one composite clock trigger an error.
- Parent selection is implicit: the highest-index component with parents wins, which assumes component type ordering matches intended parent ownership.
- Temporary component records are freed after use, so repeated or unexpected reuse is impossible.

## Test/build signals
- Build signal: `CLK_OF_DECLARE("ti,composite-clock", ...)` exposes the assembly path.
- Runtime signal: unresolved components show `retry` debug messages and rely on `ti_dt_clk_init_retry_clks()`.
- Runtime signal: successful composite assembly yields a registered OF provider plus alias for the composite name.
