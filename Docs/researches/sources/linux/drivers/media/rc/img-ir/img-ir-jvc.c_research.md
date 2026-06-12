# Research: sources/linux/drivers/media/rc/img-ir/img-ir-jvc.c

## Purpose
This file supplies the JVC protocol descriptor for the ImgTec hardware decoder. It teaches the generic ImgTec hardware core the JVC pulse-distance timings, scancode layout, and scancode-filter translation.

## Important APIs/Data Structures
The key exported object is `struct img_ir_decoder img_ir_jvc`. Local helpers are `img_ir_jvc_scancode()` and `img_ir_jvc_filter()`. The descriptor advertises `RC_PROTO_BIT_JVC`, `IMG_IR_CODETYPE_PULSEDIST`, 527.5 us units, 16-bit payloads, leader timing, 0/1 symbol timing, and fixed free-time limits.

## Control Flow
When the hardware core receives a 16-bit raw value, it calls `img_ir_jvc_scancode()`. The helper splits raw bits into 8-bit customer and data fields and returns `RC_PROTO_JVC` with scancode `customer << 8 | data`. If rc-core installs a filter, `img_ir_jvc_filter()` reorders scancode fields into the raw hardware bit order.

## Dependencies
It depends on `img-ir-hw.h` for the decoder contract and rc-core protocol constants. It is selected into the decoder table only when the corresponding ImgTec JVC configuration is enabled.

## Integration Points
`img-ir-hw.c` preprocesses this descriptor, converts its timings to registers, invokes the scancode callback from IRQ context, and uses the filter callback for normal and wake filters.

## Risks
The protocol accepts only length 16; any hardware length quirk or filter field-order mistake will reject valid keys or match the wrong keys. The file has no repeat handling, so repeat behavior depends on rc-core key repeat rather than a JVC hardware repeat path.

## Test/Build Signals
Build signal is successful linkage of `img_ir_jvc` when configured. Runtime signals are correct JVC scancodes from known customer/data pairs, filter matches for selected keys, and no decode for non-16-bit payloads.
