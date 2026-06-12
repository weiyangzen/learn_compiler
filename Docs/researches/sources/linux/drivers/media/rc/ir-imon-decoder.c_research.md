# Research: sources/linux/drivers/media/rc/ir-imon-decoder.c

## Purpose
This file implements the software raw decoder and encoder for the iMON IR protocol. It handles iMON's 30-bit checked bitstream and special stick/mouse behavior.

## Important APIs/Data Structures
The registered handler is `imon_handler`. Key functions are `ir_imon_decode()`, `ir_imon_decode_scancode()`, `ir_imon_encode()`, and `ir_imon_register()`. Protocol constants include `IMON_UNIT`, `IMON_BITS`, and `IMON_CHKBITS`. State lives in `dev->raw->imon`.

## Control Flow
The decoder consumes timing events in unit-sized chunks. It starts on a header pulse, alternates check and data phases, validates check bits for selected positions, and when finished calls `ir_imon_decode_scancode()`. That helper toggles stick keyboard mode for a specific code, converts stick movement to arrow-key scancodes or relative mouse events, then calls `rc_keydown()`. Encoder emits the header and check/data unit sequence, coalescing adjacent same-polarity events.

## Dependencies
It depends on `rc-core-priv.h`, raw event timing helpers, input relative/key reporting for stick mouse mode, and rc-core handler registration.

## Integration Points
Raw iMON devices such as `imon_raw.c` can feed this decoder. The handler registers `RC_PROTO_BIT_IMON`, carrier 38 kHz, and a raw-register initializer for stick mode.

## Risks
The protocol cannot always distinguish incomplete messages from messages with low bits set, so error recovery waits for a long space. Stick-mode side effects report both input relative events and rc-key events, which must stay synchronized.

## Test/Build Signals
Validation should include valid 30-bit iMON frames, check-bit failures, error recovery after 10 ms space, stick keyboard/mouse toggle behavior, encoded event round trips, and handler registration/unregistration.
