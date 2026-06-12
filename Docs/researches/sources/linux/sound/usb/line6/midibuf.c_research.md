# Research: sources/linux/sound/usb/line6/midibuf.c

## Purpose
`midibuf.c` implements a circular MIDI message buffer used to frame Line 6 MIDI input/output streams and handle running-status style message reads.

## Important APIs/data structures
Public functions are `line6_midibuf_init()`, `line6_midibuf_reset()`, `line6_midibuf_bytes_free()`, `line6_midibuf_bytes_used()`, `line6_midibuf_write()`, `line6_midibuf_read()`, `line6_midibuf_ignore()`, and `line6_midibuf_destroy()`. Internal helpers detect MIDI message length, empty state, and full state.

## Control flow
Initialization allocates a fixed buffer and resets positions. Write skips a trailing active-sense byte, truncates to free space, copies with wraparound, and marks full when write catches read. Read determines whether the next byte is a status byte, fixes some PODxt RX channel/status quirks, resolves message length or searches for the next status byte, optionally waits for complete messages unless split mode is enabled, copies with wraparound, injects repeated status when needed, and clears full.

## Dependencies
It depends only on kernel allocation/string helpers and `midibuf.h`.

## Integration points
`midi.c` uses one input and one output buffer. `driver.c` writes incoming control MIDI into the input buffer before dispatching complete messages.

## Risks
MIDI framing is subtle: incomplete sysex or unknown-length messages can block reads when split mode is off. Active-sense skipping changes the reported consumed length. Buffer functions are not internally locked; callers must serialize.

## Test/build signals
Unit-style signals would include wraparound reads/writes, running status, split vs nonsplit behavior, PODxt status correction, and overflow handling through `line6_midibuf_ignore()`.
