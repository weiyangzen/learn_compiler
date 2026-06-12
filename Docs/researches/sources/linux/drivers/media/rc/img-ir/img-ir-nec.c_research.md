# Research: sources/linux/drivers/media/rc/img-ir/img-ir-nec.c

## Purpose
This file defines NEC-family support for the ImgTec hardware decoder, covering normal NEC, extended NEC, and NEC32 variants plus NEC repeat codes.

## Important APIs/Data Structures
The exported descriptor is `img_ir_nec`. Helpers are `img_ir_nec_scancode()` and `img_ir_nec_filter()`. It uses `bitrev8()` for NEC32 bit-order conversion and `is_power_of_2()` to distinguish exact protocol requests from protocol guessing. Timing data uses 562.5 us units and `IMG_IR_CODETYPE_PULSEDIST`.

## Control Flow
The scancode helper treats zero-length data as `IMG_IR_REPEATCODE`, requires 32 bits otherwise, splits raw data in `ddDDaaAA` order, validates inverted address/command fields, and chooses `RC_PROTO_NEC`, `RC_PROTO_NECX`, or `RC_PROTO_NEC32`. The filter helper receives a scancode/mask and protocol bitmap, picks a protocol if ambiguous, creates inverted fields where required, and writes the raw data/mask order expected by hardware.

## Dependencies
It depends on the ImgTec hardware decoder contract, rc-core NEC protocol constants, `<linux/bitrev.h>`, and `<linux/log2.h>`.

## Integration Points
The hardware core installs its timings, calls its scancode callback from decoded-data IRQs, switches to repeat timings while waiting for NEC repeat frames, and uses its filter callback for wake-capable filters.

## Risks
NEC variants are differentiated by inverted-field validation and scancode width, so partially masked filters can select an unintended variant. Repeat codes are represented as zero-length hardware messages, which makes correct free-time and repeat timing conversion important.

## Test/Build Signals
Validation should include normal NEC, NECX, NEC32, repeat frames, exact wake filters, ambiguous normal filters, and rejection of malformed inverted command/address pairs.
