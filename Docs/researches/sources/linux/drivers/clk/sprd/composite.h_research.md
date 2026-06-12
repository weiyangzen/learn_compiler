# Research: sources/linux/drivers/clk/sprd/composite.h

## Purpose
This header defines the Spreadtrum composite-clock container type and the macro family used by SoC drivers to declare composite clocks concisely. It is the template layer that maps SoC register descriptions into `struct sprd_comp` instances.

## Important APIs/Data Structures
`struct sprd_comp` embeds `struct sprd_mux_ssel`, `struct sprd_div_internal`, and `struct sprd_clk_common`. The macro families `SPRD_COMP_CLK_TABLE`, `SPRD_COMP_CLK`, `SPRD_COMP_CLK_DATA`, and their `_OFFSET` variants populate that structure and choose the appropriate common-clock `CLK_HW_INIT*` form. `hw_to_sprd_comp()` is the container helper used by `composite.c`, and `sprd_comp_ops` is declared for the instantiated clocks to reference.

## Control Flow
The header has no runtime logic, but its macros determine how runtime control will behave by encoding register offset, mux bitfield, optional mux translation table, divider bitfield, parent representation, and flags directly into static objects. The `_DATA` variants are especially important for drivers like SC9863A that use `struct clk_parent_data` instead of plain parent-name arrays.

## Dependencies
It depends on `common.h`, `mux.h`, and `div.h`. Those dependencies reflect the implementation split: mux and divider helpers live elsewhere, while the composite object only aggregates their metadata.

## Integration Points
`sc9860-clk.c` and `sc9863a-clk.c` rely heavily on these macros for programmable peripheral clocks. Because the header supports both string-parent and hardware-parent initialization styles, it serves both older and newer SoC description patterns in this directory.

## Risks
The macros are compact but easy to misuse because one wrong shift, width, or offset silently generates a valid object with incorrect hardware behavior. The `_OFFSET` variants also encode cases where divider bits live in a different register than mux bits, so callers must understand register layout precisely.

## Test/Build Signals
The main signal is whether large SoC driver tables compile cleanly with the chosen macro variant. At runtime, correct rate selection and parent switching on macro-instantiated clocks validate that the static field encoding was right.
