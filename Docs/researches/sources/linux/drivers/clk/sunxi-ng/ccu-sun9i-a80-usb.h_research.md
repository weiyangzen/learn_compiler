# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun9i-a80-usb.h

## Purpose
This header defines the local ID boundary for the A80 USB CCU and anchors the implementation to the published dt-binding clock/reset IDs.

## Important APIs/Data Structures
- Includes `dt-bindings/clock/sun9i-a80-usb.h` and `dt-bindings/reset/sun9i-a80-usb.h`.
- Defines `CLK_NUMBER` as `CLK_USB_HSIC + 1`, matching the highest exported clock in the implementation.

## Control Flow
- No executable flow.
- The constant is used to size `clk_hw_onecell_data` in `ccu-sun9i-a80-usb.c`.

## Dependencies
- Depends on the USB dt-binding headers.
- Consumed by the A80 USB CCU implementation.

## Integration Points
- Keeps the CCU export table consistent with DT-visible IDs for USB clocks and resets.

## Risks
- If the binding header changes without the implementation following, `CLK_NUMBER` can become stale and truncate or overrun the export table.

## Test/Build Signals
- Build signal is correct array sizing and successful compilation.
- Runtime signal is correct lookup of all exported USB clock IDs, especially the highest-numbered HSIC clock.
