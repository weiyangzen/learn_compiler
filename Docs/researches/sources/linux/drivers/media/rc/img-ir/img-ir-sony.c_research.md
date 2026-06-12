# Research: sources/linux/drivers/media/rc/img-ir/img-ir-sony.c

## Purpose
This file supplies Sony SIRC support for the ImgTec hardware decoder, covering Sony 12-bit, 15-bit, and 20-bit protocol variants.

## Important APIs/Data Structures
The exported descriptor is `img_ir_sony`. Local callbacks are `img_ir_sony_scancode()` and `img_ir_sony_filter()`. It uses `IMG_IR_CODETYPE_PULSELEN`, 600 us units, variable free-time length from 12 to 20 bits, and protocol bits for `RC_PROTO_SONY12`, `RC_PROTO_SONY15`, and `RC_PROTO_SONY20`.

## Control Flow
The scancode callback selects behavior from the hardware-reported bit length, checks that the corresponding protocol is enabled, extracts function, device, and optional subdevice fields, and emits a packed scancode `device << 16 | subdevice << 8 | function`. The filter callback guesses or honors an exact Sony variant, masks fields that cannot be represented by shorter formats, writes raw filter data, and tightens min/max length when an exact 15- or 20-bit variant is selected.

## Dependencies
It depends on `img-ir-hw.h`, rc-core Sony protocol constants, and `is_power_of_2()` via included kernel helpers.

## Integration Points
The hardware core uses this descriptor for pulse-length timing conversion, variant gating through `enabled_protocols`, and raw match filter programming.

## Risks
Sony variants overlap in field layout; ambiguous masks can be guessed into the wrong variant. Hardware masking cannot cleanly distinguish some high device bits from extended bits for Sony12, so the filter callback deliberately intersects masks.

## Test/Build Signals
Validation should include all three Sony lengths, enabled-protocol gating, filters for device/subdevice/function combinations, and rejection of unrepresentable Sony20 high device masks.
