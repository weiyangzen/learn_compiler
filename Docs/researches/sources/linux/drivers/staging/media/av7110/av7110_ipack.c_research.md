# Research: sources/linux/drivers/staging/media/av7110/av7110_ipack.c

## Purpose
`av7110_ipack.c` implements incremental MPEG PES repacking for AV7110 streams. It scans byte streams for PES start codes, rebuilds bounded PES packets in an `ipack` buffer, optionally adjusts private AC3 substream metadata, and emits completed chunks through a caller-provided callback.

## Important APIs/data structures
- `av7110_ipack_init()` allocates the repack buffer, stores the output callback, initializes state, and resets counters.
- `av7110_ipack_reset()`, `av7110_ipack_flush()`, and `av7110_ipack_free()` manage parser state and buffer lifetime.
- `av7110_ipack_instant_repack()` is the streaming parser/repacker entry point.
- Internal `send_ipack()` rewrites PES length/header fields and invokes `p->func(p->buf, p->count, p->data)`.
- `struct ipack` is defined in `dvb_filter.h` and carries parser state such as `found`, `cid`, `plength`, `mpeg`, `count`, `repack_subids`, and the output callback.

## Control flow
Initialization allocates `p->buf` with `vmalloc()` and clears parser state. `av7110_ipack_instant_repack()` consumes input byte by byte, first recognizing `00 00 01`, then classifying stream IDs and reading PES length/header fields. Payload bytes are copied by `write_ipack()`, which emits via `send_ipack()` when the buffer fills. When the declared packet length is reached or `av7110_ipack_flush()` is called for indefinite-length data, `send_ipack()` patches the length and callback-delivers the packet, then prepares the next PES header according to MPEG1 or MPEG2 state.

## Dependencies
The code depends on constants and `struct ipack` from `dvb_filter.h`, prototypes from `av7110_ipack.h`, `dvb_filter_get_ac3info()` for AC3 frame parsing, and kernel `vmalloc`, `vfree`, and `memcpy` helpers.

## Integration points
AV7110 stream handling code can feed transport or PES fragments into `av7110_ipack_instant_repack()` and receive normalized PES buffers through the callback stored in `struct ipack`. The AC3 substream correction path integrates with DVD/private stream users through `PRIVATE_STREAM1` and `repack_subids`.

## Risks
The parser is a hand-written state machine and is sensitive to malformed or split headers. `send_ipack()` assumes enough bytes exist before peeking private stream offsets; truncated or inconsistent PES headers can lead to incorrect AC3 metadata or dropped output. Recursive `write_ipack()` handles oversize writes but depends on the buffer being large enough for the header conventions.

## Test/build signals
Build signals are successful compilation with `dvb_filter.h` and `av7110_ipack.h`. Runtime signals include correct callback packet sizes, stable behavior across packet boundaries split between calls, valid AC3 substream frame counts, and no memory allocation failures during initialization.
