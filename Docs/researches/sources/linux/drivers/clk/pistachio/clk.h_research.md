# Research: sources/linux/drivers/clk/pistachio/clk.h

## Purpose
Defines the static descriptor structures and helper macros used to describe the Pistachio clock topology in a data-driven way.

## Important APIs/Data Structures
- Descriptor structs `pistachio_gate`, `pistachio_mux`, `pistachio_div`, `pistachio_fixed_factor`, and `pistachio_pll` model each clock class.
- `struct pistachio_pll_rate_table` encodes the precomputed parameters expected by the PLL implementation.
- Macros such as `GATE`, `MUX`, `DIV`, `DIV_F`, `FIXED_FACTOR`, `PLL`, and `PLL_FIXED` make the large static arrays in `clk-pistachio.c` concise and less error-prone.
- `struct pistachio_clk_provider` packages the OF node, mapped base, and `clk_onecell_data`.
- Function declarations expose the provider and registration helpers implemented in `clk.c` and `clk-pll.c`.

## Control Flow
This header itself has no runtime flow. It standardizes how Pistachio clock descriptions are authored and how helper functions interact with those descriptions.

## Dependencies
Depends on `<linux/clk-provider.h>` and on the companion implementation files that consume these descriptor types.

## Integration Points
Acts as the shared contract between the SoC-specific descriptor arrays in `clk-pistachio.c`, the generic helper loops in `clk.c`, and the PLL registration logic in `clk-pll.c`.

## Risks
The macros hide important fields such as parent counts and flags, so descriptor mistakes usually show up as runtime clock miswiring rather than obvious source-level errors. Because IDs are embedded in the static tables, they must stay aligned with the DT binding headers.

## Test/Build Signals
A full Pistachio build exercises the declarations, macros, and helper prototypes. Runtime coverage comes from successful registration of clocks described through each macro family.
