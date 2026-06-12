# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-v3s.h

## Purpose
This header provides the V3/V3s CCU clock ID namespace used by the implementation file when populating `clk_hw_onecell_data` and reset mappings.

## Important APIs/Data Structures
- Includes `dt-bindings/clock/sun8i-v3s-ccu.h` and `dt-bindings/reset/sun8i-v3s-ccu.h`.
- Defines local aliases such as `CLK_PLL_CPU`, `CLK_AHB1`, `CLK_DRAM`, `CLK_MBUS`, and `CLK_PLL_DDR1`.
- The numeric constants line up with indices used in `sun8i_v3s_hw_clks`.

## Control Flow
- No executable flow exists here.
- The file participates indirectly by giving the `.c` file stable indices for onecell clock export and reset numbering.

## Dependencies
- Depends entirely on the dt-binding headers it includes.
- Used by `ccu-sun8i-v3s.c`.

## Integration Points
- Bridges internal CCU tables to DT-visible clock/reset IDs.
- Any consumer using the V3/V3s CCU binding ultimately depends on these values remaining stable.

## Risks
- ID drift relative to the binding headers or the populated hardware clock array would create hard-to-debug consumer mismatches.
- Sparse local aliases can hide the fact that many IDs come from the included dt-bindings rather than this file itself.

## Test/Build Signals
- Build signal is that `ccu-sun8i-v3s.c` compiles and array initializers using these IDs remain in range.
- Runtime signal is correct onecell lookup for DT consumers referencing V3/V3s CCU IDs.
