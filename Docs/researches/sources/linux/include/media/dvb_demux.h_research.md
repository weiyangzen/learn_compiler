# Research: sources/linux/include/media/dvb_demux.h

## Purpose
This header defines the software DVB demux implementation state and APIs that implement the abstract `demux.h` interface. It manages feeds, filters, PID state, software TS packet filtering, section assembly, continuity checks, and driver start/stop callbacks.

## Important APIs/Data Structures
- `enum dvb_dmx_filter_type` distinguishes TS and section feeds.
- `enum dvb_dmx_state` tracks filter/feed lifecycle.
- `struct dvb_demux_filter` embeds a `dmx_section_filter`, precomputed masks, state, index, type, feed pointer, and private hardware handle.
- `struct dvb_demux_feed` embeds either `dmx_ts_feed` or `dmx_section_feed`, stores callbacks, PID, timeout, buffer flags, TS/PES type, continuity state, PES length, and list/index data.
- `struct dvb_demux` embeds `struct dmx_demux` and stores driver callbacks, users count, filter/feed arrays, frontend list, PES filters/PIDs, TS scratch buffer, locks, continuity storage, and speed counters.
- Public APIs include `dvb_dmx_init()`, `dvb_dmx_release()`, `dvb_dmx_swfilter_packets()`, `dvb_dmx_swfilter()`, `dvb_dmx_swfilter_204()`, and `dvb_dmx_swfilter_raw()`.

## Control Flow
Drivers prefill capabilities, private data, feed/filter counts, and `start_feed`/`stop_feed` callbacks, then call `dvb_dmx_init()`. Clients allocate and start feeds through the embedded `dmx_demux` operations. Hardware drivers deliver incoming TS data into one of the software filter functions; the demux parses sync bytes, checks continuity, filters by PID, assembles sections if needed, and calls registered feed callbacks. Release frees internal allocations without freeing the containing driver object.

## Dependencies
The header includes time, timer, spinlock, mutex, and `media/demux.h`. It depends on DVB UAPI constants such as `DMX_PES_OTHER` and MPEG-TS packet semantics.

## Integration Points
It is used by DVB adapter drivers that need software filtering above raw TS hardware. `dmxdev.h` exposes this demux to userspace, while hardware callbacks start and stop actual PID acquisition.

## Risks
Feed/filter array sizes must match hardware and memory constraints. Continuity counter and PUSI handling affect section correctness after discontinuities. The users count has a fixed `MAX_DVB_DEMUX_USERS` limit. Packet-size-specific filters require correct buffer sizing, especially 188 versus 204 byte packets. Private av7110 fields and handles should not be generalized casually.

## Test/Build Signals
Tests should initialize/release with different feed/filter counts, feed aligned and misaligned TS buffers, process 204-byte packets, verify PID and section filtering, test raw delivery, continuity-error flags, CRC behavior, and start/stop callback sequencing.
