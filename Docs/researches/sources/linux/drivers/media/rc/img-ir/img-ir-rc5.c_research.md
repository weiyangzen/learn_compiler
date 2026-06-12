# Research: sources/linux/drivers/media/rc/img-ir/img-ir-rc5.c

## Purpose
This file defines Philips RC-5 support for the ImgTec hardware decoder. It provides biphase timing parameters and scancode extraction for standard RC5.

## Important APIs/Data Structures
The exported descriptor is `img_ir_rc5`. Local callbacks are `img_ir_rc5_scancode()` and `img_ir_rc5_filter()`. The descriptor uses `IMG_IR_CODETYPE_BIPHASE`, secondary decoder enable, MSB-first secondary bit order, 888.888 us timing units, and a fixed 14-bit free-time length.

## Control Flow
The scancode helper compensates for a hardware quirk by shifting raw data right by two bits, then extracts start, toggle, address, and command fields. It extends the command using the second start bit for extended RC5 command numbering. A missing start bit returns `-EINVAL`; otherwise it emits `RC_PROTO_RC5` with address/command scancode and toggle state. The filter callback always returns `-EINVAL`.

## Dependencies
It depends on `img-ir-hw.h` and rc-core RC5 protocol constants. It also depends on biphase hardware support not being disabled by code-type quirks in `img-ir-hw.c`.

## Integration Points
The hardware core selects this descriptor, writes biphase timings, and calls the scancode callback from `img_ir_handle_data()`. Because filtering is unsupported, wake filters and normal hardware scancode filters are disabled for RC5.

## Risks
The raw right-shift quirk is essential; changing hardware length behavior can misalign every decoded field. Since filter support is absent, users expecting RC5 wake filtering receive `-EINVAL` through rc-core.

## Test/Build Signals
Runtime validation should include known RC5 frames with both toggle states and commands above 0x3f. Filter attempts should fail cleanly. Build depends on the ImgTec RC5 configuration option.
