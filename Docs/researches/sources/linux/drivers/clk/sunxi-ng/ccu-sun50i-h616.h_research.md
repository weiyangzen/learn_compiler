# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-h616.h

## Purpose
This header declares the internal clock index map for the H616 main CCU driver. It supplements public binding IDs with local numbering needed for exported intermediate roots and internal array layout.

## Important APIs/Data Structures
- Numeric macros like `CLK_PLL_DDR1`, `CLK_PLL_VIDEO2`, `CLK_PLL_AUDIO_HS`, `CLK_AXI`, `CLK_AHB3`, and `CLK_BUS_DRAM` identify positions in the driver’s `clk_hw_onecell_data`.
- Comments capture export intent, such as PRCM-visible PLLs, DVFS-visible CPU clocks, and the fact that most module clocks and bus gates are exported except DRAM.
- `CLK_NUMBER` uses `CLK_BUS_TCON_LCD1 + 1` to size the exported array.

## Control Flow
- No runtime logic is implemented here.
- `ccu-sun50i-h616.c` includes this header and uses the macros to populate `sun50i_h616_hw_clks`.
- The comments serve as the design-time guide for which generated clock definitions should become externally visible.

## Dependencies
- Includes `dt-bindings/clock/sun50i-h616-ccu.h` and `dt-bindings/reset/sun50i-h616-ccu.h`.
- Must stay aligned with the implementation file’s exported clock table.

## Integration Points
- Provides the local numbering contract between the H616 implementation and Linux’s onecell clock provider interface.
- Indirectly defines the IDs that DT consumers rely on once the CCU is registered.

## Risks
- The header mixes binding-derived and implementation-local indices, so maintenance errors can silently shift consumer-visible mappings.
- `CLK_NUMBER` errors would truncate or oversize the exported `hws[]` array.
- Divergence from the implementation file would manifest as wrong clock lookups rather than obvious compile failures.

## Test/Build Signals
- Compile success of the H616 CCU implementation is the immediate build signal.
- Runtime verification comes from correct DT clock resolution and stable availability of the advertised H616 clock IDs.
