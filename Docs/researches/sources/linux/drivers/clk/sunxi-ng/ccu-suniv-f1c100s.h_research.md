# Research: sources/linux/drivers/clk/sunxi-ng/ccu-suniv-f1c100s.h

## Purpose
This header provides the F1C100s CCU clock ID namespace and imports the binding-level clock/reset definitions used by the implementation.

## Important APIs/Data Structures
- Includes `dt-bindings/clock/suniv-ccu-f1c100s.h` and `dt-bindings/reset/suniv-ccu-f1c100s.h`.
- Defines local aliases for PLL outputs and top-level buses such as `CLK_PLL_CPU`, `CLK_PLL_PERIPH`, `CLK_AHB`, and `CLK_APB`.
- Sets `CLK_NUMBER` to `CLK_IR + 1`.

## Control Flow
- No runtime control flow.
- Values are consumed by `ccu-suniv-f1c100s.c` to index the exported hardware clock table.

## Dependencies
- Depends on the suniv dt-binding headers.
- Used by the F1C100s CCU implementation.

## Integration Points
- Connects DT-visible clock IDs to the onecell table exported by the implementation.

## Risks
- As with the other CCU ID headers, stale numbering would misalign consumer lookups and can be difficult to diagnose from symptoms alone.

## Test/Build Signals
- Build signal is valid array indexing in the implementation.
- Runtime signal is correct DT clock lookup for F1C100s devices, especially around the highest numbered IDs.
