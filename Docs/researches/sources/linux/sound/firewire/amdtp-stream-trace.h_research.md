# Research: sources/linux/sound/firewire/amdtp-stream-trace.h

## Purpose

`amdtp-stream-trace.h` defines the Linux tracepoint used by the FireWire AMDTP stream engine to record packet timing, addressing, CIP header, payload size, data-block counts, DBC, packet index, IRQ context, and trace index.

## Important APIs and Data Structures

- `TRACE_SYSTEM` is `snd_firewire_lib`.
- `TRACE_EVENT(amdtp_packet, ...)` defines the `amdtp_packet` trace event.
- Trace fields include cycle time, second, cycle, channel, source/destination node IDs, dynamic CIP header bytes, payload quadlets, data blocks, data block counter, packet index, IRQ flag, and per-callback index.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point trace generation back to this header.

## Control Flow

`amdtp-stream.c` defines `CREATE_TRACE_POINTS` before including this header, which causes `trace/define_trace.h` to instantiate the tracepoint. Packet build and parse paths call `trace_amdtp_packet()` when tracing is enabled or unconditionally through generated static keys.

## Dependencies

The header depends on Linux tracepoint infrastructure and on `amdtp_stream` fields such as context channel, stream direction, unit, and FireWire parent device/card IDs. It also uses `CYCLES_PER_SECOND`, which is defined in `amdtp-stream.c` before inclusion.

## Integration Points

The tracepoint integrates AMDTP streaming with ftrace/perf-style tracing under the `snd_firewire_lib` trace system. It provides diagnostics for packet sequence, timing, DBC continuity, payload sizing, and CIP contents without changing runtime behavior when disabled.

## Risks

The header is included through trace generation mechanics, so include paths and macro ordering are important. It assumes the passed stream has a valid FireWire unit and context. Dynamic CIP header length is zero when no CIP header is present, and trace consumers must handle that case.

## Test and Build Signals

Build signals include successful compilation of `amdtp-stream.o` with `CFLAGS_amdtp-stream.o := -I$(src)` and generated trace symbols. Runtime signals include the `snd_firewire_lib:amdtp_packet` event appearing in tracing, sensible source/destination IDs for input versus output streams, empty CIP arrays for no-header streams, and packet fields matching stream activity.
