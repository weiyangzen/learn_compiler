# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun4i-a10.h

## Purpose
This header defines the local exported-clock numbering used by the shared A10/A20 CCU driver. It complements the public dt-bindings with driver-specific slot constants and final `CLK_NUMBER_*` bounds for the two supported SoC variants.

## Important APIs/data structures
- It includes dt-binding headers for `sun4i-a10-ccu`, `sun7i-a20-ccu`, and the shared reset binding.
- Local defines cover exported PLL-derived roots and bus roots such as `CLK_PLL_CORE`, `CLK_PLL_AUDIO_BASE`, `CLK_AXI`, `CLK_AHB`, `CLK_APB0`, and `CLK_APB1`.
- `CLK_NUMBER_SUN4I` and `CLK_NUMBER_SUN7I` set the onecell provider sizes for A10 and A20 respectively.

## Control flow
No executable control flow exists. The header shapes how `ccu-sun4i-a10.c` fills its A10 and A20 `clk_hw_onecell_data` tables and where driver-local exported clocks sit relative to public dt-binding IDs.

## Dependencies
The file depends on the three dt-binding headers it includes. Those bindings provide most IDs; this header adds local constants for internal/exported helper clocks.

## Integration points
Its direct integration point is `ccu-sun4i-a10.c`. Indirectly, any device-tree consumer requesting A10/A20 CCU clocks depends on the numbering discipline this header establishes.

## Risks
The split between public dt-binding IDs and local exported helper IDs is subtle. If the local numbering shifts without synchronized driver changes, the onecell table can expose the wrong clocks. The presence of two SoC-specific `CLK_NUMBER` bounds also raises the chance of updating one path but not the other.

## Test/build signals
There are no local tests. Build-time table initialization in `ccu-sun4i-a10.c` is the primary signal, and runtime validation comes from correct clock resolution for both the A10 and A20 compatibles.
