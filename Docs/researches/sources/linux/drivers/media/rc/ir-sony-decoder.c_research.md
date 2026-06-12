# Research: sources/linux/drivers/media/rc/ir-sony-decoder.c

## Purpose
This file implements software decode/encode for Sony SIRC 12-, 15-, and 20-bit pulse-length variants.

## Important APIs/Data Structures
The handler is `sony_handler`. Core routines are `ir_sony_decode()` and `ir_sony_encode()`. `ir_sony_timings` describes pulse-length generation. State lives in `dev->raw->sony`.

## Control Flow
Decode recognizes header pulse/space, reads pulse-length encoded bits, and treats sufficiently long remaining space as frame completion. Based on bit count and enabled protocols, it bit-reverses device/subdevice/function fields and emits the matching Sony protocol. Encoding packs function, device, and optional subdevice into raw order and calls `ir_raw_gen_pl()`.

## Dependencies
It depends on `rc-core-priv.h`, bit-reversal helpers, raw pulse-length generation, timing helpers, and rc-core enabled protocol masks.

## Integration Points
Raw rc receivers use this handler for Sony12, Sony15, and Sony20 protocol bits. The handler registers a 40 kHz carrier and Sony trailer timeout.

## Risks
Variant selection is solely bit-count based after trailer detection, so short trailing spaces can delay or corrupt completion. Field packing differs by variant and must remain aligned with rc-core scancode conventions.

## Test/Build Signals
Tests should include all three Sony lengths, disabled protocol masks, invalid bit counts, encode/decode round trips, and carrier/min-timeout registration.
