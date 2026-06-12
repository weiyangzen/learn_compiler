# Research: sources/linux/drivers/clk/actions/owl-divider.h

## Purpose
Declares the Owl divider clock metadata structure, wrapper object, constructor macros, and helper prototypes.

## Important APIs/Data Structures
- `struct owl_divider_hw`: register offset, shift, width, divider flags, optional `struct clk_div_table *table`.
- `struct owl_divider`: embeds `owl_divider_hw` plus `owl_clk_common`.
- Macros: `OWL_DIVIDER_HW`, `OWL_DIVIDER`.
- Helpers: `hw_to_owl_divider()`, `owl_divider_helper_recalc_rate()`, `owl_divider_helper_set_rate()`.

## Control Flow
This header enables static declaration of divider clocks. SoC files use `OWL_DIVIDER` to create initialized instances with `&owl_divider_ops`; composite code may instead use the lighter `OWL_DIVIDER_HW` metadata for embedded rate blocks.

## Dependencies
- Requires `owl-common.h`.
- Depends on `owl-divider.c` to implement the exported helpers and ops.
- Uses `struct clk_div_table` from CCF through included headers.

## Integration Points
- Consumed directly by SoC files and by `owl-composite.h`.
- The metadata layout is interpreted by generic and Owl-specific divider helpers at runtime.

## Risks
- `table` is mutable, not `const`, so accidental writes would not be prevented.
- Constructor macros encode `regmap = NULL` and rely on later probe-time patching through `owl_clk_set_regmap()`.
- Static initializers can encode bad register field widths with no local validation.

## Test/Build Signals
- Successful expansion in SoC clock tables is the main build signal.
- Runtime signal is that `hw_to_owl_divider()` layout assumptions match the objects created by the macros.
