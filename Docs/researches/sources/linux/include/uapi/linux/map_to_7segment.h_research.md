# Research: sources/linux/include/uapi/linux/map_to_7segment.h

## Purpose
This header maps character-code values to 7-segment display bit patterns for simple numeric/alphanumeric segmented displays.

## Important APIs/data structures
- The main exported content is a table of 7-segment bitmasks for digits, selected letters, punctuation, and blank/unsupported entries.
- Segment bit assignments represent the hardware-independent glyph contract that drivers can translate to actual pins.
- There are no structs or functions.

## Control flow
Code converts an input character to an index, fetches the bitmask, and sends it to 7-segment hardware or emulation. The map supplies a fixed fallback for characters that cannot be represented.

## Dependencies
The header is standalone.

## Integration points
It integrates with auxdisplay/front-panel drivers and user-facing diagnostic displays that need stable glyph conversion.

## Risks
7-segment displays cannot represent all letters cleanly, so visual ambiguity is inherent. Bit ordering must match the consumer's expectations. Changing existing patterns can regress visible output and tests.

## Test/build signals
Signals include compile tests and golden mask tests for `0`-`9`, common hex letters, dash/blank, and unsupported character behavior.
