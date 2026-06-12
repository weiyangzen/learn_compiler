# Research: sources/linux/sound/hda/core/trace.c

## Purpose
`trace.c` instantiates the HD-audio tracepoints declared in `trace.h`. It is intentionally small because Linux tracepoint definitions require exactly one compilation unit to define `CREATE_TRACE_POINTS`.

## Important APIs/Data Structures
The file does not export callable functions. It defines `CREATE_TRACE_POINTS` before including `trace.h`, causing trace events such as `hda_send_cmd`, `hda_get_response`, `hda_unsol_event`, `snd_hdac_stream_start`, and `snd_hdac_stream_stop` to be emitted as tracepoint objects.

## Control Flow
There is no runtime control flow in this source beyond static tracepoint definition. Other HDA core files call the generated `trace_*` helpers compiled from `trace.h`.

## Dependencies
It depends directly on the trace event declarations in the local `trace.h` and the kernel tracepoint infrastructure pulled in by that header.

## Integration Points
`stream.c` uses the generated stream start/stop trace helpers. Bus/verb handling code elsewhere in HDA core can use the command, response, and unsolicited-event tracepoints generated here.

## Risks
If another compilation unit also defines `CREATE_TRACE_POINTS` for this header, duplicate symbol definitions occur. If this file is omitted from the build, tracepoint declarations may compile but link-time definitions will be missing.

## Test/Build Signals
Build/link success is the main signal. Runtime validation is available through ftrace/perf trace events under the `hda` trace system, where command, response, unsolicited event, and stream transitions should appear when enabled.
