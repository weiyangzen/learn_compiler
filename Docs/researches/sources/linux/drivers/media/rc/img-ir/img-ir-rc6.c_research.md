# Research: sources/linux/drivers/media/rc/img-ir/img-ir-rc6.c

## Purpose
This file supplies RC6 mode 0 support for the ImgTec hardware decoder, including hardware-specific header recovery for the RC6 trailer-bit quirk.

## Important APIs/Data Structures
The exported object is `img_ir_rc6`. Local callbacks are `img_ir_rc6_scancode()` and `img_ir_rc6_filter()`. The descriptor uses `IMG_IR_CODETYPE_BIPHASE`, primary decoder enable, active-high input polarity, MSB-first bit order, custom timing values, and fixed 21-bit free-time constraints.

## Control Flow
The scancode callback shifts raw data to compensate for the way the hardware reports the double-length trailer bit. It extracts two trailer samples, mode, address, and command. Equal trailer samples are invalid, nonzero modes are rejected, and valid mode 0 frames emit `RC_PROTO_RC6_0` with address/command and toggle from the second trailer bit. The filter callback is intentionally unsupported.

## Dependencies
It depends on `img-ir-hw.h` and rc-core RC6 constants. Hardware compatibility is additionally constrained by the biphase interrupt quirk configured by `img-ir-hw.c`.

## Integration Points
The hardware decoder core converts the descriptor timings, enables the biphase decoder, calls `img_ir_rc6_scancode()` from IRQ context, and exposes RC6_0 as an allowed protocol when compatible.

## Risks
The timing values are documented as coming from RTL test cases rather than protocol defaults, so they are tightly coupled to this hardware block. Unsupported filters mean no RC6 hardware wake filtering. Only RC6 mode 0 is accepted despite broader RC6 variants existing in rc-core.

## Test/Build Signals
Tests should verify RC6_0 address/command decode, toggle behavior, rejection of nonzero modes, rejection of equal trailer bits, and graceful filter failure.
