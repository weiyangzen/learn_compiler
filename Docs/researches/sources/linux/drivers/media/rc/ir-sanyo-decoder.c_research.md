# Research: sources/linux/drivers/media/rc/ir-sanyo-decoder.c

## Purpose
This file implements software raw decode/encode for the Sanyo IR protocol, which uses NEC-like timing with a 13-bit address, inverse address, command, and inverse command layout.

## Important APIs/Data Structures
The handler is `sanyo_handler`. Key routines are `ir_sanyo_decode()` and `ir_sanyo_encode()`. `ir_sanyo_timings` describes pulse-distance encoding. State lives in `dev->raw->sanyo`.

## Control Flow
Decode recognizes the Sanyo header, reads 42 pulse-distance bits, supports a long repeat space before any bits, then validates command inverse on trailer completion. It bit-reverses address and command fields and emits `RC_PROTO_SANYO`. Encoding constructs the raw 42-bit message from bit-reversed scancode and inverse fields, then calls `ir_raw_gen_pd()`.

## Dependencies
It depends on `rc-core-priv.h`, bit-reversal helpers, raw pulse-distance generation, timing margin helpers, and rc-core repeat/key APIs.

## Integration Points
Raw rc receivers use this handler when Sanyo protocol is enabled. It registers carrier 38 kHz and minimum timeout derived from the trailer space.

## Risks
The decoder comments out inverse-address validation, so command checksum is the primary integrity check. Repeat detection happens in the bit-space state before any data bits, which depends on accurate header parsing.

## Test/Build Signals
Signals include valid Sanyo decode, command checksum rejection, repeat recognition, encode output shape, and module handler registration.
