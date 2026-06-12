# Research: sources/linux/drivers/clk/actions/owl-composite.h

## Purpose
Defines the composite-clock container and macro constructors used by Owl SoC files to instantiate mux+gate+rate clocks without repetitive boilerplate.

## Important APIs/Data Structures
- `union owl_rate`: can hold `struct owl_divider_hw`, `struct owl_factor_hw`, or `struct clk_fixed_factor`.
- `struct owl_composite`: embeds `owl_mux_hw`, `owl_gate_hw`, `union owl_rate`, optional `fix_fact_ops`, and `struct owl_clk_common`.
- Macro constructors: `OWL_COMP_DIV`, `OWL_COMP_DIV_FIXED`, `OWL_COMP_FACTOR`, `OWL_COMP_FIXED_FACTOR`, `OWL_COMP_PASS`.
- `hw_to_owl_comp()` container helper.

## Control Flow
The macros statically initialize `struct owl_composite` instances with the correct `CLK_HW_INIT*` operation table and component fields for the intended composite flavor. At runtime, the clock framework invokes the `clk_ops` chosen by the macro, which then interprets the relevant member of `union owl_rate`.

## Dependencies
- Includes all lower-level Owl component headers and thereby depends on their hardware field definitions and `clk_ops`.
- References `clk_fixed_factor_ops` from the common framework.
- Requires parent-name arrays or single parent names supplied by SoC files.

## Integration Points
- This header is the primary DSL for the large topology tables in `owl-s500.c`, `owl-s700.c`, and `owl-s900.c`.
- Its macro initializers produce objects consumed via `struct owl_clk_common *` arrays and `clk_hw_onecell_data` tables.
- Bridges static topology declaration with runtime behavior implemented in `owl-composite.c`.

## Risks
- The `union owl_rate` design depends on the selected macro matching the runtime `clk_ops`; mixing them would compile but misinterpret fields.
- Macro-based static initializers can hide subtle parent or flag mistakes in SoC files.
- Because some macros use `CLK_HW_INIT` and others `CLK_HW_INIT_PARENTS`, parent list shape errors are easy to encode.

## Test/Build Signals
- Compile coverage across the SoC files is the main build signal because these macros expand directly in static object definitions.
- Runtime validation comes from successful registration and correct mux/gate/rate behavior of instantiated clocks.
