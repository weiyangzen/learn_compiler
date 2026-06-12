# Research: sources/linux/drivers/media/rc/ir-xmp-decoder.c

## Purpose
This file implements the software raw decoder for the XMP IR protocol. It decodes two half-frames of nibble timing data into an XMP scancode.

## Important APIs/Data Structures
The handler is `xmp_handler`; the main routine is `ir_xmp_decode()`. State lives in `dev->raw->xmp` and includes `count`, state, and an array of captured nibble durations. Protocol constants define leader, nibble prefix, half-frame space, trailer space, and unit.

## Control Flow
Decode starts on a leader pulse, records nibble space durations, transitions through half-frame leaders, and waits for trailer space. At trailer, it requires 16 captured nibbles, derives a divider from the fourth nibble, converts durations into nibbles, validates two checksums and matching subaddress halves, warns on unexpected OEM, then emits `RC_PROTO_XMP` for toggle 0 or repeats for nonzero toggle.

## Dependencies
It depends on rc-core raw internals, timing helpers, module registration, and rc-core key/repeat APIs.

## Integration Points
Raw receivers use this handler for `RC_PROTO_BIT_XMP`. Unlike many other protocol handlers in this group, it has no encoder callback.

## Risks
The divider is inferred dynamically from captured timing and can reject valid marginal signals if the fourth nibble is noisy. Toggle handling treats all nonzero toggles as repeats, and XMP-1/XMP-2 differences are intentionally ignored.

## Test/Build Signals
Validation should include complete 16-nibble frames, half-frame handling, checksum failures, subaddress mismatch, toggle-repeat behavior, and too-many/too-few nibble rejection.
