# Research: sources/linux/drivers/media/rc/img-ir/img-ir-sharp.c

## Purpose
This file provides Sharp protocol support for the ImgTec hardware decoder. It describes the no-leader pulse-distance timing and translates Sharp raw frames to rc-core scancodes.

## Important APIs/Data Structures
The exported descriptor is `img_ir_sharp`. Local callbacks are `img_ir_sharp_scancode()` and `img_ir_sharp_filter()`. The descriptor uses secondary decoder enable, `IMG_IR_CODETYPE_PULSEDIST`, `d1validsel`, 20 percent tolerance, 15-bit messages, and explicit secondary symbol timings `s10` and `s11`.

## Control Flow
`img_ir_sharp_scancode()` requires 15 bits, extracts 5-bit address, 8-bit command, expansion bit, and check bit. It accepts only the first half of the Sharp message by requiring expansion set and check clear, then emits `RC_PROTO_SHARP`. The filter helper maps scancode address/command to raw order and, when command bits are masked, constrains expansion/check bits to match the first half.

## Dependencies
It depends on `img-ir-hw.h` and rc-core Sharp protocol constants. It relies on the ImgTec secondary decoder path for protocols without a leader symbol.

## Integration Points
The hardware core uses the descriptor's secondary timings, calls the scancode helper from IRQ handling, and uses the filter helper to program raw match registers.

## Risks
Sharp messages have paired halves, but this hardware integration deliberately reports the first half only. Incorrect expansion/check filtering can match the echo half or miss command-specific wake events.

## Test/Build Signals
Runtime checks should include known Sharp scancodes, rejection of second-half frames, command-filter matching, and validation that 15-bit free-time limits are enforced.
