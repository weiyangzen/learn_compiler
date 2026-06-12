# Research: sources/linux/drivers/staging/media/av7110/dvb_filter.c

## Purpose
`dvb_filter.c` provides two small MPEG/DVB helpers for the AV7110 staging driver: AC3 frame metadata extraction and PES-to-TS packetization.

## Important APIs/data structures
- `dvb_filter_get_ac3info()` scans a byte buffer for an AC3 sync word, fills `struct dvb_audio_info`, and derives bitrate, frequency, and frame size from static tables.
- `dvb_filter_pes2ts_init()` initializes a `struct dvb_filter_pes2ts` packetizer with PID, callback, private data, and TS sync/header bytes.
- `dvb_filter_pes2ts()` emits one or more 188-byte TS packets from a PES buffer, maintaining continuity counter and payload-start state.
- Static tables `freq`, `ac3_bitrates`, and `ac3_frames` encode AC3 lookup values.

## Control flow
AC3 parsing scans until `0x0b77`, validates enough bytes, decodes frame and sample-rate fields, and fills the audio info structure. PES-to-TS initialization seeds the TS header with sync byte and PID. Packetization emits full 184-byte payload packets first, clearing payload-start after the first packet, then emits a final packet with adaptation-field stuffing when the remaining payload is shorter than 184 bytes.

## Dependencies
The file depends on kernel module/string helpers and declarations from `dvb_filter.h`. The packetizer callback is supplied by the caller and is responsible for consuming a complete TS packet.

## Integration points
`av7110_ipack.c` calls `dvb_filter_get_ac3info()` when repacking private AC3 substreams. Other AV7110 MPEG paths can use `dvb_filter_pes2ts()` to hand TS packets to demux or transport output callbacks.

## Risks
`dvb_filter_get_ac3info()` scans `b[1]` while `c < count`, so callers should provide buffers large enough for the sync scan. AC3 table indices rely on header bits being valid; malformed frames can produce zero frame sizes. `dvb_filter_pes2ts()` mutates a reusable internal TS buffer and assumes callbacks do not retain it without copying.

## Test/build signals
Build requires `dvb_filter.h`. Runtime checks include continuity counter increments, correct payload-start bit only on the first TS packet, final-packet stuffing correctness, and AC3 metadata matching known test frames.
