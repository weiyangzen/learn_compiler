# Research: sources/linux/sound/hda/common/controller_trace.h

## Purpose
`controller_trace.h` defines ftrace tracepoints for the common HD-audio controller. It captures PCM lifecycle, trigger, and position events for debugging stream behavior without adding ad hoc logging.

## Important APIs/data structures
- `TRACE_SYSTEM hda_controller` names the trace subsystem.
- `TRACE_EVENT(azx_pcm_trigger)` records card number, stream index, and trigger command.
- `TRACE_EVENT(azx_get_position)` records card number, stream index, byte position, and delay.
- `DECLARE_EVENT_CLASS(azx_pcm)` defines the common `stream_tag` payload for open, close, hw_params, and prepare events.
- `DEFINE_EVENT()` instantiates `azx_pcm_open`, `azx_pcm_close`, `azx_pcm_hw_params`, and `azx_pcm_prepare`.

## Control flow
`controller.c` defines `CREATE_TRACE_POINTS` before including this header, so this header emits tracepoint definitions in that compilation unit. Other inclusions would use the same declarations guarded by `_TRACE_HDA_CONTROLLER_H`. The final `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` section is outside the include guard as required by Linux tracepoint headers and pulls in `<trace/define_trace.h>`.

## Dependencies
The header depends on `<linux/tracepoint.h>` and forward declarations of `struct azx` and `struct azx_dev`. The trace fields dereference `chip->card->number`, `dev->core.index`, and `dev->core.stream_tag`, so users must pass initialized controller and stream objects.

## Integration points
`controller.c` calls these tracepoints in PCM open, close, hw_params, prepare, trigger, and position reporting. Users can observe them through kernel tracing infrastructure under the `hda_controller` event system.

## Risks
- The tracepoint payload assumes non-null `chip`, `chip->card`, and `dev`. Call sites that trace failed stream assignment could be dangerous if `dev` is null.
- Trace format stability matters for external tooling that parses event names or fields.
- The header path is set to `.`; moving the file without updating `TRACE_INCLUDE_PATH` can break trace generation.

## Test/build signals
- The main build signal is successful compilation of `controller.c` with tracepoint generation.
- Runtime signals are visible events in ftrace/perf for `hda_controller:azx_*` while opening, preparing, triggering, and playing/capturing PCM streams.
