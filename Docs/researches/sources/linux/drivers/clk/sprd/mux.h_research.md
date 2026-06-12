# Research: sources/linux/drivers/clk/sprd/mux.h

## Purpose
This header defines the metadata and macros for Spreadtrum mux clocks. It lets SoC descriptions represent source-selection registers as static `clk_hw` objects with either plain name-based parents or richer `clk_parent_data` parents.

## Important APIs/Data Structures
`struct sprd_mux_ssel` stores the bit position, width, and optional translation table for a mux field. `struct sprd_mux` combines that metadata with `struct sprd_clk_common`. The macros `SPRD_MUX_CLK`, `SPRD_MUX_CLK_TABLE`, `SPRD_MUX_CLK_DATA`, and `SPRD_MUX_CLK_DATA_TABLE` populate those objects, while `hw_to_sprd_mux()`, `sprd_mux_helper_get_parent()`, `sprd_mux_helper_set_parent()`, and `sprd_mux_ops` define the public interface.

## Control Flow
Although the header itself does not execute, it shapes runtime parent-switch behavior by encoding whether a mux uses raw indices or a translation table and by choosing which `CLK_HW_INIT*` initializer style is used. That matters because SC9860 mostly uses plain parent-name arrays, while SC9863A relies on `clk_parent_data` and hardware parent references more often.

## Dependencies
The header depends on `common.h`, which provides the base wrapper and `clk_hw` embedding. It also depends on `mux.c` to supply the helper functions and the operation table referenced by the declaration macros.

## Integration Points
Every SPRD SoC driver in this subset uses these macros repeatedly for bus and peripheral source selection. `composite.h` also embeds `_SPRD_MUX_CLK` directly, so this header influences both standalone mux clocks and composite clocks.

## Risks
Incorrect table encoding or parent ordering creates silent logical mismatches because the generated objects are otherwise type-correct. The API is minimal, so any future hardware with nonstandard mux semantics would likely need a new helper path rather than reuse of these macros.

## Test/Build Signals
The strongest build signal is successful expansion of large parent tables in SC9860 and SC9863A. Runtime confirmation comes from expected parent names, stable source switching, and correct clock rate selection after parent changes.
