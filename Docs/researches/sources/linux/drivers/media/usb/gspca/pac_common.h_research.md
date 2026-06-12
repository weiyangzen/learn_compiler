# Research: sources/linux/drivers/media/usb/gspca/pac_common.h

## Purpose
`pac_common.h` provides shared Pixart PAC207BCA/PAC73xx stream helpers for gspca subdrivers. Its main job is to define the PAC start-of-frame marker, a persistent SOF search state machine, and a common autogain ignore-frame constant used after exposure/gain changes.

## Important APIs and Data Structures
- `PAC_AUTOGAIN_IGNORE_FRAMES` is set to `2`, documenting that at least two delivered frames should be ignored after an exposure or gain update because capture and USB transfer lag the setting change.
- `pac_sof_marker[5]` is the fixed byte pattern `{0xff, 0xff, 0x00, 0xff, 0x96}`.
- `pac_find_sof(struct gspca_dev *gspca_dev, u8 *sof_read, unsigned char *m, int len)` scans a packet buffer and returns a pointer immediately after the marker when found.
- `sof_read` is caller-owned persistent state, allowing the marker to span USB packet boundaries.

## Control Flow
The scanner iterates byte by byte over `m[0..len)`. It advances through five states matching the marker bytes. State 2 tolerates repeated `0xff` bytes, and state 4 can fall back to state 2 when another `0xff` is encountered. On a full match, it logs a frame debug message, resets `*sof_read` to zero, and returns `m + i + 1`. On mismatch it resets to zero unless a fallback transition is explicitly handled.

## Dependencies
- The function expects `struct gspca_dev` and `gspca_dbg()` from the gspca core.
- Callers must include this header from a C file that has already included the gspca definitions.
- The header defines `static` objects/functions, so each including subdriver gets its own internal copy.

## Integration Points
- `pac7311.c` includes this header and uses both `pac_find_sof()` and `pac_sof_marker`.
- Other PAC-family subdrivers can use the same scanner if their streams carry the same SOF sequence.
- The scanner returns the payload start, not the marker start, so callers subtract `sizeof pac_sof_marker` when they need to trim the previous frame correctly.

## Risks
- Because the function is in a header as `static`, any behavior fix requires all includers to rebuild and may create duplicate private implementations.
- The state machine assumes only this five-byte fixed marker is authoritative; devices with variant headers need separate handling.
- Callers are responsible for initializing and preserving `sof_read` around stream start and packet processing. Incorrect lifecycle handling can miss frame boundaries.
- The returned pointer convention is easy to misuse: it points after the marker.

## Test and Build Signals
- Build signal: any includer must have `gspca.h` definitions available before including this header.
- Unit-like signal: feeding marker bytes split across several calls should return `NULL` until the final byte and then return the pointer after `0x96`.
- Runtime signal: gspca frame debug output should report SOF discoveries at packet offsets.
- Regression signal: repeated `0xff` sequences before a marker should not permanently desynchronize the parser.
