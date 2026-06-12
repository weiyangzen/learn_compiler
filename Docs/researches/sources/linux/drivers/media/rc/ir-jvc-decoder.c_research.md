# Research: sources/linux/drivers/media/rc/ir-jvc-decoder.c

## Purpose
This file implements the software raw decoder and encoder for the JVC pulse-distance IR protocol.

## Important APIs/Data Structures
The main handler is `jvc_handler`; major functions are `ir_jvc_decode()` and `ir_jvc_encode()`. State is kept in `dev->raw->jvc`, including current bits, count, first/repeat state, previous bits, and toggle. Timing is described by `ir_jvc_timings`.

## Control Flow
Decode starts on a JVC header pulse and space, reads 16 pulse-distance bits, requires trailer timing, and emits a bit-reversed 16-bit scancode on the first frame. Subsequent same-bit frames without a new header are treated as repeats. Encoding bit-reverses the scancode into raw order and calls `ir_raw_gen_pd()`.

## Dependencies
It depends on `rc-core-priv.h`, `<linux/bitrev.h>`, timing margin helpers, raw pulse-distance generation, and module handler registration.

## Integration Points
Raw rc devices can use this handler when `RC_PROTO_BIT_JVC` is enabled. It emits `RC_PROTO_JVC` through `rc_keydown()` and repeats through `rc_repeat()`.

## Risks
Repeat detection relies on `old_bits` and the absence/presence of a new header. Duration reuse through `decrease_duration()` means malformed long spaces can affect state transitions if margins are too permissive.

## Test/Build Signals
Signals include handler init log, successful 16-bit JVC decode, repeat recognition, invalid repeat rejection, and encode output accepted by the decoder.
