# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun9i-a80.h

## Purpose
This header defines the exported clock ID namespace for the main A80 CCU driver and links it to the published dt-binding clock/reset identifiers.

## Important APIs/Data Structures
- Includes `dt-bindings/clock/sun9i-a80-ccu.h` and `dt-bindings/reset/sun9i-a80-ccu.h`.
- Declares local aliases for major PLLs and interconnect clocks such as `CLK_PLL_C0CPUX`, `CLK_GTBUS`, `CLK_AHB0`, `CLK_APB1`, `CLK_ATS`, and `CLK_TRACE`.
- `CLK_NUMBER` is derived from `CLK_BUS_UART5 + 1`.

## Control Flow
- No runtime logic.
- The constants are consumed by `ccu-sun9i-a80.c` when building the onecell clock table.

## Dependencies
- Depends on the A80 CCU binding headers.
- Used only as an ID contract by the implementation and its consumers.

## Integration Points
- Connects CCU-internal arrays to DT-visible clock IDs used across the A80 platform.
- `CLK_NUMBER` defines the exported table size expected by the generic provider registration.

## Risks
- Any mismatch between this numbering, the binding headers, and the implementation arrays will cause wrong clock resolution at runtime.
- Because many IDs are inherited from dt-bindings, local maintainers can miss upstream binding changes.

## Test/Build Signals
- Build signal is clean compilation and in-range array initializers in the `.c` file.
- Runtime signal is successful DT clock lookup for high-level A80 consumers.
