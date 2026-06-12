# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_mux.h

## Purpose

This header declares the vidtv MPEG-TS mux abstraction. The mux combines PSI tables, PCR packets, encoder-generated PES packets, continuity counters, and null padding into a stream delivered back to the bridge.

## Important APIs/Data Structures

- `struct vidtv_mux_timing` tracks jiffies, a 27 MHz PCR clock, and configured PCR/SI periods.
- `struct vidtv_mux_si` stores PAT, PMT, SDT, NIT, and EIT table pointers.
- `struct vidtv_mux_pid_ctx` stores per-PID continuity counters in a hash table.
- `struct vidtv_mux` owns frontend/device pointers, timing, mux rate, PID contexts, callback, buffer, channels, SI context, work item, PCR PID, transport/network ids, network name, and private callback data.
- `struct vidtv_mux_init_args` supplies construction parameters.
- Public APIs are `vidtv_mux_init()`, `vidtv_mux_destroy()`, `vidtv_mux_start_thread()`, and `vidtv_mux_stop_thread()`.

## Control Flow

- The bridge creates a mux with init args and starts/stops its worker when demux feeds become active or idle.
- The mux worker periodically emits PCR, PSI, encoder payloads, and null packets, then invokes the callback with complete TS packets.
- Destroy stops the worker and frees PID contexts, SI, channels, buffer, and mux state.

## Dependencies

- Linux hashtable, workqueue, and integer APIs.
- DVB frontend type for accessing frontend statistics/property cache.
- Vidtv PSI and channel abstractions.

## Integration Points

- `vidtv_bridge.c` owns the mux and supplies the packet-available callback.
- `vidtv_channel.c` initializes channels and SI tables used by the mux.
- `vidtv_pes.c`, `vidtv_ts.c`, and `vidtv_psi.c` provide packet writers called by the mux implementation.

## Risks

- Workqueue lifecycle must be synchronized with bridge feed stop and module removal.
- Continuity counters are per PID; missing PID context creation causes invalid continuity or null pointer use.
- Buffer sizing must handle worst-case SI, PES, PCR, and null padding for each tick.

## Test/Build Signals

- Compile signal is clean use by bridge, channel, and mux implementation.
- Runtime signals are aligned 188-byte packets, monotonically updated PCR/continuity counters, periodic PSI insertion, and callback delivery while streaming.
