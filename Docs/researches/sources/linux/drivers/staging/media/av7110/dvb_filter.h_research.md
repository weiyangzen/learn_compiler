# Research: sources/linux/drivers/staging/media/av7110/dvb_filter.h

## Purpose
`dvb_filter.h` defines MPEG stream constants, PES/TS helper data structures, elementary stream metadata structures, and helper prototypes used by AV7110 stream filtering and repacking code.

## Important APIs/data structures
- `struct dvb_filter_pes2ts` stores a TS packet buffer, continuity counter, callback, and callback private pointer.
- `struct ipack` stores PES repacker buffer, parser state, stream ID, PES flags/length fields, callback, and private data.
- `struct dvb_video_info`, `struct mpg_picture`, and `struct dvb_audio_info` model parsed MPEG video/audio metadata.
- Constants cover MPEG stream IDs, picture/start-code IDs, PES flags, TS header/adaptation bits, and initial video defaults.
- Prototypes expose `dvb_filter_pes2ts_init()`, `dvb_filter_pes2ts()`, and `dvb_filter_get_ac3info()`.

## Control flow
The header itself has no execution flow. It establishes the state fields consumed by `av7110_ipack.c` and `dvb_filter.c`: packetizers initialize the structures, update counters/parse state as input arrives, and invoke callbacks when output is ready.

## Dependencies
The declarations use kernel integer types such as `u8` and `u32`. Implementations depend on this header for stream ID and TS/PES bit masks.

## Integration points
It is shared by the AV7110 repacker and MPEG filter helpers. The constants provide the common vocabulary between PES parsing, AC3 inspection, and TS packet generation.

## Risks
Because this header stores parser state layout, any structure changes affect all callers that allocate `struct ipack` or `struct dvb_filter_pes2ts`. Macro values are wire-format constants and should not be altered. Some metadata structs appear broader than the functions in this subset, so unused fields can still be contractual for other AV7110 code.

## Test/build signals
Compile-time validation comes from all AV7110 filter/repacker users building with consistent structure definitions. Runtime validation is indirect through PES parsing, TS packetization, AC3 detection, and any MPEG metadata consumers.
