# Research: sources/linux/include/media/demux.h

## Purpose
This header defines the low-level DVB demux kernel ABI between hardware-specific demux drivers and the hardware-independent demux layer. It covers transport-stream feeds, section feeds, frontend connectivity, callbacks, and demux operations.

## Important APIs/Data Structures
- `enum ts_filter_type` selects TS packet, payload-only, decoder, and demux routing behavior.
- `struct dmx_ts_feed` and `struct dmx_section_feed` define feed state and callbacks for setting, starting, stopping, and managing filters.
- `struct dmx_section_filter` contains filter value, mask, mode, and parent/private pointers.
- `dmx_ts_cb` and `dmx_section_cb` define data-delivery callbacks, including split buffers and discontinuity flags.
- `enum dmx_frontend_source`, `struct dmx_frontend`, and `enum dmx_demux_caps` describe TS sources and demux capabilities.
- `struct dmx_demux` is the main operation table for open/close/write, feed allocation, frontend registration/connection, PES PID queries, and private STC access.

## Control Flow
Drivers expose a `dmx_demux` with capability bits and callback implementations. Clients open the demux, allocate TS or section feeds, configure PID/filter parameters, and start filtering. Hardware or software demux code delivers matching data through the registered callbacks, using one or two buffer spans for ring-buffer wraparound. Frontend management registers possible sources and connects one source before data is filtered.

## Dependencies
The header includes Linux types, errno, list, time, and the DVB demux UAPI `<linux/dvb/dmx.h>`. It is consumed by higher-level DVB demux and dmxdev headers.

## Integration Points
`dvb_demux.h` implements a software demux using this API, while `dmxdev.h` exposes it to userspace demux/DVR nodes. Hardware drivers plug in by implementing `struct dmx_demux` operations and feed callbacks.

## Risks
Feed lifecycle rules are strict: filtering should be stopped before release, and section filters must not be allocated or released while filtering. Buffer callbacks must handle overflow and wraparound correctly. The frontend model is noted as a future media-controller replacement area, so assumptions about topology may be legacy. The private `get_stc` hook is undocumented and discouraged outside av7110.

## Test/Build Signals
Tests should allocate/release TS and section feeds, run PID filtering, section CRC filtering, memory-based write filtering, frontend add/connect/disconnect paths, overflow handling, timeout delivery, and PES PID reporting. Build signals include clean compilation of `dvb_demux`, `dmxdev`, and hardware demux users.
