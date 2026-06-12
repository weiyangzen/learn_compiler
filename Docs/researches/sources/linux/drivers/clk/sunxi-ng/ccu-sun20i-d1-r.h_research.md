# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun20i-d1-r.h

## Purpose
This header provides the local clock-index contract for the D1 PRCM CCU driver. It supplements the public dt-binding IDs with the driver-local `CLK_NUMBER` bound used to size the onecell clock array.

## Important APIs/data structures
- It includes `<dt-bindings/clock/sun20i-d1-r-ccu.h>` and `<dt-bindings/reset/sun20i-d1-r-ccu.h>`, so the externally visible IDs live in those headers.
- `CLK_R_APB0` is defined locally, reflecting a local slot choice in the driver’s `clk_hw_onecell_data`.
- `CLK_NUMBER` is set to `CLK_BUS_R_CPUCFG + 1`, establishing the expected maximum array size.

## Control flow
There is no executable control flow. The header influences control indirectly by constraining how `ccu-sun20i-d1-r.c` lays out its `hws[]` table and validates the exported clock count.

## Dependencies
Its main dependencies are the D1 R-CCU dt-binding headers. Those bindings provide the symbolic IDs that the driver fills during registration.

## Integration points
The integration point is direct inclusion by `ccu-sun20i-d1-r.c`. Any consumer of the driver’s onecell clock provider depends on the index space this header finalizes.

## Risks
This file is small, but index drift is high impact. If `CLK_NUMBER` lags the highest exported ID, the driver can under-allocate its clock table. If the local slot aliases a public ID incorrectly, downstream clock consumers may receive the wrong `clk_hw`.

## Test/build signals
There are no direct tests. Build-time validation is indirect through array initializers in the driver; runtime validation depends on the correct mapping of device-tree clock IDs to exported hardware clocks.
