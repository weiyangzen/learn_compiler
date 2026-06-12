# Research: sources/linux/sound/hda/core/trace.h

## Purpose
`trace.h` declares trace events for HD-audio core command traffic, unsolicited responses, and stream start/stop transitions. It defines the `hda` trace system consumed by kernel tracing tools.

## Important APIs/Data Structures
Trace events include `hda_send_cmd`, `hda_get_response`, `hda_unsol_event`, and an `hdac_stream` event class used by `snd_hdac_stream_start` and `snd_hdac_stream_stop`. Event payloads include device names, command/responses, codec addresses, unsolicited response values, and stream tags.

## Control Flow
The header uses standard `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` macros. When included normally, it declares trace helpers; when included by `trace.c` with `CREATE_TRACE_POINTS`, it emits definitions. The trailing `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h` inclusion are required by the kernel trace generator.

## Dependencies
The file depends on Linux tracepoint headers, device naming, and HD-audio core structures from `sound/hdaudio.h`.

## Integration Points
HDA command execution, response handling, unsolicited event processing, and stream trigger code can call the generated trace helpers. Users interact with these through kernel tracing facilities rather than ALSA controls.

## Risks
Tracepoint field formats become user-visible ABI for tracing scripts. Changes to field names or print formats can break diagnostics. Including the header with incorrect `TRACE_INCLUDE_PATH` or without the matching `trace.c` definition unit breaks tracepoint generation.

## Test/Build Signals
Compilation with kernel tracing enabled verifies macro expansion. Runtime signals are visible trace records under the `hda` subsystem when events are enabled in tracefs.
