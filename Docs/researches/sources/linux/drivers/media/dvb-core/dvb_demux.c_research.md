# Research: sources/linux/drivers/media/dvb-core/dvb_demux.c

## Purpose

This file implements the core DVB demultiplexer API and software MPEG-TS filtering. It allocates TS and section feeds, manages section filters, connects demux frontends, dispatches incoming transport-stream packets to registered callbacks, supports memory-fed demux input, and exports the software filter entry points used by hardware drivers and higher-level DVB devices.

## Important APIs/data structures

- `struct dvb_demux` owns filter/feed arrays, feed and frontend lists, demux callbacks, mutex/spinlock, continuity-check storage, and the public embedded `struct dmx_demux`.
- `struct dvb_demux_feed` represents allocated TS or section feeds, including PID, state, callback union, PES type, continuity counter, buffer flags, and section assembly state.
- `struct dvb_demux_filter` wraps `struct dmx_section_filter`, with precomputed masks and linked-list chaining for multiple filters on one section feed.
- Exported entry points are `dvb_dmx_init()`, `dvb_dmx_release()`, `dvb_dmx_swfilter_packets()`, `dvb_dmx_swfilter()`, `dvb_dmx_swfilter_204()`, and `dvb_dmx_swfilter_raw()`.
- Public demux methods installed into `dmx_demux` include open/close/write, allocate/release TS feeds, allocate/release section feeds, add/remove/get/connect/disconnect frontends, and get PES PIDs.

## Control flow

`dvb_dmx_init()` allocates `filter` and `feed` arrays, marks entries free, optionally allocates continuity-check storage, initializes frontend/feed lists, fills default CRC/memcopy callbacks, installs public `dmx_demux` methods, and initializes locks.

For incoming TS data, `dvb_dmx_swfilter()` and `dvb_dmx_swfilter_204()` resynchronize on packet sync bytes, buffer partial packets, normalize 204-byte packets when needed, and call `dvb_dmx_swfilter_packet()` under the demux spinlock. Packet dispatch extracts the PID, optionally records TEI and continuity counter problems, and walks active feeds. TS feeds receive full packets or payload-only data through their TS callback, and decoder feeds may call `write_to_decoder`. Section feeds pass TS payload through section reassembly, PUSI handling, padding checks, CRC validation, and section filter matching before invoking the section callback.

Feed allocation transitions entries from `DMX_STATE_FREE` to allocated/ready states. Starting a feed calls the demux driver's `start_feed()` and then marks filtering active under the spinlock. Stopping calls `stop_feed()` and clears filtering state. Section filters are allocated per section feed, linked into a filter chain, precomputed by `prepare_secfilters()`, and released with automatic stop if currently filtering.

## Dependencies

The demux core depends on `media/dvb_demux.h`, CRC32 helpers, `vmalloc`, Linux list/mutex/spinlock primitives, user-copy helpers for memory frontend writes, and module parameters controlling TS check behavior. It depends on lower-level demux drivers to supply `start_feed`, `stop_feed`, and optional `write_to_decoder`, while upper layers supply TS/section callbacks.

## Integration points

Hardware drivers feed received TS bytes into `dvb_dmx_swfilter*()` or provide their own hardware filtering while using the same feed API. `dvb_net.c` allocates section or TS feeds for MPE/ULE networking. DVR and demux character-device layers outside this file use the embedded `dmx_demux` operations. Media graph and frontend connections are represented through `dmx_frontend` lists and connect/disconnect methods.

## Risks

The main risks are synchronization and packet-boundary correctness. Active feeds are walked under a spinlock while callbacks are invoked, so callbacks must be compatible with that context. Section reassembly must handle missing PUSI, discontinuities, padding, truncated sections, and CRC failure without leaking stale data. Feed state transitions depend on the mutex and spinlock being taken in the intended order. `dvbdmx_write()` copies arbitrary userspace input and feeds it as TS only when connected to `DMX_MEMORY_FE`; incorrect frontend state would expose invalid injection paths.

## Test/build signals

Build signals include successful compilation with demux support and no type or callback signature mismatches in users of `struct dmx_demux`. Runtime signals include correct allocation/release of TS and section feeds, expected `start_feed`/`stop_feed` calls, clean delivery of known TS packets to callbacks, CRC discard reporting for bad sections, continuity/TEI flags when enabled, and successful memory frontend writes. Regression tests should cover partial packet buffering, 188-byte and 204-byte streams, duplicate DVR PID feeds, multiple section filters on one feed, and release while filtering is active.
