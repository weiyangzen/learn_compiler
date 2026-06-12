# Research: sources/linux/sound/firewire/motu/amdtp-motu-trace.h

## Purpose

Defines tracepoints for inspecting MOTU AMDTP data block source packet headers and embedded message fields.

## Important APIs and Data Structures

Trace events are `data_block_sph` and `data_block_message`. They call local helper prototypes `copy_sph()` and `copy_message()` implemented in `amdtp-motu.c`, and record source node, destination node, data block count, and dynamic arrays of timestamps or messages.

## Control Flow

When enabled, the tracepoint fast paths identify packet direction from `amdtp_stream`, copy selected per-data-block fields out of the packet payload, and format them with `__print_array()`.

## Dependencies

Depends on Linux tracepoint infrastructure, FireWire parent device lookup, AMDTP stream direction fields, and inclusion from `amdtp-motu.c` with `CREATE_TRACE_POINTS`.

## Integration Points

Integrates MOTU packet debugging with ftrace/perf while keeping copy logic in the C file that understands packet layout.

## Risks

Trace helper prototypes must match the static helper definitions. Dynamic array sizes are based on packet data block counts, so malformed descriptors would affect tracing output.

## Test and Build Signals

Signals include successful trace header compilation, visible `snd_firewire_motu:data_block_sph` and `data_block_message` events, and plausible SPH/message arrays during streaming.
