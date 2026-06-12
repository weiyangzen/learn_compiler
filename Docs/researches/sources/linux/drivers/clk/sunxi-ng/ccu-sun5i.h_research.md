# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun5i.h

## Purpose
This header defines the internal clock numbering used by the shared sun5i-family CCU implementation. It aligns the variant export arrays with the public dt-binding IDs while documenting which clocks are exported or kept implicit.

## Important APIs/Data Structures
- `#define` constants such as `CLK_PLL_CORE`, `CLK_PLL_AUDIO_BASE`, `CLK_AXI`, `CLK_AHB`, `CLK_APB0`, `CLK_APB1`, and `CLK_TCON_CH1_SCLK` establish indices in the variant `clk_hw_onecell_data` tables.
- Comments describe special exports, including HDMI-related PLL outputs and the broad exposure of AHB/APB/module/USB/DRAM clocks.
- `CLK_NUMBER` is defined as `CLK_IEP + 1`, determining the array size expected by the implementation.

## Control Flow
- This file has no runtime behavior.
- Its constants are consumed by `ccu-sun5i.c` when building the A10s, A13, and GR8 exported clock tables.
- The comment annotations act as the specification for which portions of the shared clock tree are externally visible.

## Dependencies
- Includes `dt-bindings/clock/sun5i-ccu.h` and `dt-bindings/reset/sun5i-ccu.h`.
- Depends on `ccu-sun5i.c` maintaining consistent `hws[]` population across all three supported variants.

## Integration Points
- Provides the numbering contract for the legacy sun5i onecell clock providers.
- Couples the shared implementation to DT-visible clock and reset identifiers for A10s/A13/GR8 systems.

## Risks
- Shared use across multiple variants means index changes have wider blast radius than a single-SoC header.
- Sparse numbering and comments about implicit exports increase the chance of accidental mismatches during maintenance.
- `CLK_NUMBER` must remain synchronized with the highest exported binding ID or legacy consumers may observe incomplete providers.

## Test/Build Signals
- Build correctness is mainly compile-time: the implementation must compile with correctly sized `clk_hw_onecell_data` arrays.
- Runtime correctness is reflected in successful early OF clock registration and accurate DT clock lookup for the supported sun5i-family variants.
