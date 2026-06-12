# Research: sources/linux/drivers/media/rc/ir-rc5-decoder.c

## Purpose
This file implements software decode/encode for RC5, RC5x 20-bit, and StreamZap RC5-style protocols using Manchester timing.

## Important APIs/Data Structures
The handler is `rc5_handler`. Core routines are `ir_rc5_decode()` and `ir_rc5_encode()`. Timing descriptors are `ir_rc5_timings`, `ir_rc5x_timings`, and `ir_rc5_sz_timings`. State lives in `dev->raw->rc5`.

## Control Flow
The decoder consumes Manchester half-bits, detects optional RC5x inter-message space after eight bits, and finishes on trailer space. It then interprets bit count and RC5x flag to produce `RC_PROTO_RC5`, `RC_PROTO_RC5X_20`, or `RC_PROTO_RC5_SZ`, including toggle and extended command bits. Encoder converts each protocol's scancode into raw Manchester data, using two generation segments for RC5x.

## Dependencies
It depends on `rc-core-priv.h`, Manchester generation helpers, timing margin helpers, and rc-core enabled protocol masks.

## Integration Points
The handler registers all three RC5-family protocol bits, carrier 36 kHz, and emits decoded keys through rc-core. Raw receivers dispatch timing events to this handler through the rc-core raw layer.

## Risks
The state machine reuses long durations with `decrease_duration()`, so incorrect duration accounting can desynchronize Manchester phases. RC5x and StreamZap are differentiated by bit count and spacing, which makes timeout and enabled-protocol checks important.

## Test/Build Signals
Validation should cover RC5, RC5x, StreamZap, toggle handling, command extension bits, disabled protocol masks, and encode/decode compatibility.
