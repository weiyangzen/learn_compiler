# Research: sources/linux/drivers/media/rc/img-ir/img-ir-sanyo.c

## Purpose
This file defines Sanyo protocol support for the ImgTec hardware decoder. Sanyo reuses NEC-like pulse-distance timings but has a 42-bit address/inverse-address/data/inverse-data layout.

## Important APIs/Data Structures
The exported descriptor is `img_ir_sanyo`. Local callbacks are `img_ir_sanyo_scancode()` and `img_ir_sanyo_filter()`. The descriptor uses `IMG_IR_CODETYPE_PULSEDIST`, 562.5 us units, fixed 42-bit messages, and NEC-style repeat timing with zero-length repeat frames.

## Control Flow
The scancode callback treats zero-length data as a repeat, requires 42-bit messages otherwise, extracts 13-bit address and inverse address plus 8-bit command and inverse command, validates both inverse relationships, and emits `RC_PROTO_SANYO`. The filter callback rejects scancodes with bits outside the 13-bit address and 8-bit command fields, then writes raw data/mask including the inverted fields.

## Dependencies
It depends on `img-ir-hw.h`, rc-core Sanyo protocol constants, and the ImgTec hardware repeat path for zero-length repeat frames.

## Integration Points
`img-ir-hw.c` uses this descriptor for timing conversion, decoded interrupt handling, repeat-mode switching, and normal/wakeup filter programming.

## Risks
The filter creates inverted data fields but mirrors the original masks, so mask semantics must remain aligned with the inverse validation rules. Repeat recognition depends on hardware delivering a zero-bit frame using the repeat timing descriptor.

## Test/Build Signals
Validation should include 42-bit valid messages, invalid inverse address/command pairs, zero-length repeats, and filters over address and command fields.
