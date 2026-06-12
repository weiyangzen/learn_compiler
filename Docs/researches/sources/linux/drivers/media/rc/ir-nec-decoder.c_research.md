# Research: sources/linux/drivers/media/rc/ir-nec-decoder.c

## Purpose
This file implements the software raw decoder and encoder for NEC, NECX, and NEC32 pulse-distance protocols.

## Important APIs/Data Structures
The handler is `nec_handler`. Important routines are `ir_nec_decode()`, `ir_nec_scancode_to_raw()`, and `ir_nec_encode()`. State is held in `dev->raw->nec`, including bits, count, NECX flags, and state machine state. `ir_nec_timings` defines pulse-distance generation parameters.

## Control Flow
Decode recognizes NEC or NECX header pulses, header/repeat spaces, 32 data bits, trailer pulse/space, and NECX repeat handling. At completion it bit-reverses the four bytes, calls `ir_nec_bytes_to_scancode()`, and emits `rc_keydown()` with the chosen protocol or `rc_repeat()` for repeat frames. Encoding converts a scancode to raw `ddDDaaAA` order and calls `ir_raw_gen_pd()`.

## Dependencies
It depends on `rc-core-priv.h`, bit reversal helpers, raw timing helpers, `ir_nec_bytes_to_scancode()` from rc-core internals, and module registration.

## Integration Points
Any raw rc receiver can use this handler when NEC protocols are enabled. It registers carrier 38 kHz and minimum timeout based on NEC trailer space.

## Risks
NECX repeat state is protocol-specific and can be confused by malformed early spaces. NEC32 and inverted-field variants rely on correct bit reversal and byte order.

## Test/Build Signals
Test signals include NEC, NECX, NEC32 decode, repeat frames, malformed checksum behavior through `ir_nec_bytes_to_scancode()`, encode buffer sizing, and handler registration/unregistration.
