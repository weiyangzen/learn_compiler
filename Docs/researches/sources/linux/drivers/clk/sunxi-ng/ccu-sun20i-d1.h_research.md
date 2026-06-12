# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun20i-d1.h

## Purpose
This header anchors the local clock-index space for the D1 main CCU driver. It bridges public dt-binding identifiers and the driver’s internal `clk_hw_onecell_data` sizing.

## Important APIs/data structures
- The header includes the public D1 clock and reset dt-binding headers.
- Its only local symbol is `CLK_NUMBER`, defined as `CLK_BUS_CAN1 + 1`, which sets the size expectation for the exported hardware-clock array.

## Control flow
There is no executable control flow. The effect is structural: `ccu-sun20i-d1.c` uses `CLK_NUMBER` to size the onecell provider table and to ensure its indexed initializers cover the intended binding range.

## Dependencies
The dependencies are the public dt-binding headers for the D1 CCU and resets. The file assumes those IDs are authoritative and stable.

## Integration points
This header is consumed directly by `ccu-sun20i-d1.c`. Its value propagates into the registration contract seen by device-tree clients of the D1 CCU.

## Risks
The file is minimal, but an incorrect upper bound would be damaging. An undersized `CLK_NUMBER` can truncate the provider table; an oversized bound can hide missing initializers until runtime. Because the file does not define individual indices, it relies completely on external binding consistency.

## Test/build signals
There are no local tests. The strongest signals are successful compilation of array initializers in `ccu-sun20i-d1.c` and correct runtime resolution of clock IDs requested by D1 device-tree consumers.
