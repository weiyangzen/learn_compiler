# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-a64.h

## Purpose
This header defines the internal clock index layout used by the A64 CCU driver. It bridges DT binding IDs with the driver’s `clk_hw_onecell_data` indexing and documents which clocks are intentionally exported versus kept internal.

## Important APIs/Data Structures
- Preprocessor `#define` constants such as `CLK_PLL_CPUX`, `CLK_AXI`, `CLK_APB`, and `CLK_USB_OHCI0_12M` define the numeric positions used in the driver’s hardware clock array.
- `CLK_NUMBER` sets the array size expected by `clk_hw_onecell_data`.
- The included dt-binding headers are the public contract for external clock/reset consumers.

## Control Flow
- There is no runtime logic in this file.
- Its values are consumed at compile time by `ccu-sun50i-a64.c` when populating `sun50i_a64_hw_clks`.
- Comments indicate intentional holes and non-exported ranges, which matter for array sizing and stable ABI expectations.

## Dependencies
- Includes `dt-bindings/clock/sun50i-a64-ccu.h` and `dt-bindings/reset/sun50i-a64-ccu.h`.
- Depends on the corresponding `.c` file to populate the indices consistently.

## Integration Points
- Used directly by `ccu-sun50i-a64.c`.
- Indirectly shapes how device tree consumers request clocks by ID through the exported provider.
- Provides the internal numbering needed for the A64 CCU provider to match Linux’s onecell clock lookup model.

## Risks
- Any mismatch between these local indices and the `.c` file’s `hws[]` initializers will misroute clocks at runtime.
- Sparse numbering and comments about unexported clocks make manual maintenance error-prone.
- `CLK_NUMBER` must remain aligned with the highest populated index or consumers may hit truncated or out-of-bounds lookups.

## Test/Build Signals
- The main build signal is successful compilation of `ccu-sun50i-a64.c` using these constants.
- Runtime validation comes from DT clock consumers resolving IDs correctly through the CCU provider.
- The header’s small surface area means regressions usually appear as missing clocks, wrong clock routing, or failed provider lookups rather than explicit unit-test failures.
