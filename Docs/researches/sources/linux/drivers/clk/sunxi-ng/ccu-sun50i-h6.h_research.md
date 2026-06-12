# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-h6.h

## Purpose
This header defines the internal clock-numbering contract for the H6 CCU driver. It supplements the public dt-bindings with locally assigned slots for non-public roots and exported intermediate PLL outputs.

## Important APIs/Data Structures
- `#define` constants such as `CLK_OSC12M`, `CLK_PLL_CPUX`, `CLK_AXI`, `CLK_PSI_AHB1_AHB2`, and `CLK_DRAM` set indices used by the H6 driver’s `clk_hw_onecell_data`.
- Comments indicate which clocks are exported for PRCM, DVFS, PIO, or full module consumption.
- `CLK_NUMBER` defines the onecell array size as `CLK_BUS_HDCP + 1`.

## Control Flow
- No runtime control flow exists.
- The definitions are used by `ccu-sun50i-h6.c` when building the `hws[]` export map.
- The comments provide semantic guidance about intended visibility of bus gates and module clocks.

## Dependencies
- Includes `dt-bindings/clock/sun50i-h6-ccu.h` and `dt-bindings/reset/sun50i-h6-ccu.h`.
- Assumes the corresponding implementation file will keep its `clk_hw_onecell_data` aligned with this numbering.

## Integration Points
- Connects the H6 CCU implementation to DT clock consumers via stable numeric IDs.
- Documents internal/exported boundary decisions important to downstream Linux drivers consuming the provider.

## Risks
- Because some indices are local supplements around binding-provided values, renumbering can easily break consumer compatibility.
- `CLK_NUMBER` must stay synchronized with the highest exported entry or the provider can advertise an incomplete clock array.
- Sparse numbering and comment-driven conventions make accidental omissions possible during future feature additions.

## Test/Build Signals
- Successful compilation of `ccu-sun50i-h6.c` with a correctly sized `clk_hw_onecell_data` is the immediate build signal.
- Runtime signals come from correct DT clock lookup behavior and expected availability of exported H6 CCU clocks.
