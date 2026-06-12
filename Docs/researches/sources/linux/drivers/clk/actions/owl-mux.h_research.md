# Research: sources/linux/drivers/clk/actions/owl-mux.h

## Purpose
Declares the Owl mux clock metadata and constructor macro used to define parent-selectable clocks.

## Important APIs/Data Structures
- `struct owl_mux_hw`: register, shift, width.
- `struct owl_mux`: wrapper with `owl_clk_common`.
- Macros: `OWL_MUX_HW`, `OWL_MUX`.
- Helpers: `hw_to_owl_mux()`, `owl_mux_helper_get_parent()`, `owl_mux_helper_set_parent()`, `owl_mux_ops`.

## Control Flow
The `OWL_MUX` macro statically emits an initialized mux clock with `CLK_HW_INIT_PARENTS`. Runtime code in `owl-mux.c` interprets the metadata here to read and program the hardware field.

## Dependencies
- Includes `owl-common.h`.
- Depends on `owl-mux.c` for implementation.
- Requires parent arrays supplied by SoC files.

## Integration Points
- Used for standalone mux clocks and as an embedded component in `struct owl_composite`.
- Parent arrays declared in SoC files form the logical topology exported to consumers.

## Risks
- The width field must match hardware exactly; off-by-one errors would alias parent indices.
- `regmap = NULL` in static initializers requires probe-time patching before any early access.

## Test/Build Signals
- Build signal is correct macro expansion in the SoC files.
- Runtime signal is that parent indices exposed by CCF line up with device tree consumer expectations.
