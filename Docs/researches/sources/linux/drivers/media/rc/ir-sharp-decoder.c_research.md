# Research: sources/linux/drivers/media/rc/ir-sharp-decoder.c

## Purpose
This file implements software decode/encode for the Sharp IR protocol, including its two-part echoed message format.

## Important APIs/Data Structures
The handler is `sharp_handler`. Important functions are `ir_sharp_decode()` and `ir_sharp_encode()`. `ir_sharp_timings` describes pulse-distance generation for each 15-bit half. State is stored in `dev->raw->sharp`, including pulse length, bit count, and accumulated bits.

## Control Flow
Decode reads pulse/space periods without a leader. After 15 bits it expects a trailer pulse and 40 ms echo space, then reads a second 15-bit echo half. On final trailer space it validates command/extension/check inversion between halves, bit-reverses address and command, and emits `RC_PROTO_SHARP`. Encoding sends the first half with expansion/check bits, then an inverted second half.

## Dependencies
It depends on rc-core raw internals, bit-reversal helpers, timing margin helpers, raw pulse-distance generation, and module registration.

## Integration Points
Raw receivers use this handler for `RC_PROTO_BIT_SHARP`. The ImgTec hardware Sharp descriptor implements a related but hardware-specific first-half-only path.

## Risks
Two-half validation is stricter than simple single-frame protocols and can reject noisy but recognizable first halves. Denon-like check-bit variants are partly tolerated in the first half.

## Test/Build Signals
Validation should include complete Sharp two-half frames, echo spacing, checksum/inversion rejection, Denon first-half tolerance, and encode/decode compatibility.
