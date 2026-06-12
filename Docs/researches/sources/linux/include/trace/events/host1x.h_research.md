# Research: sources/linux/include/trace/events/host1x.h

## Purpose
`host1x.h` defines NVIDIA Tegra host1x tracepoints for channel lifecycle, CDMA push buffer activity, job submission, waits, and syncpoint checks.

## Important APIs/data structures
- `TRACE_SYSTEM` is `host1x`.
- Trace events: `host1x_cdma_push`, `host1x_cdma_push_wide`, `host1x_cdma_push_gather`, `host1x_channel_submit`, `host1x_channel_submitted`, `host1x_channel_submit_complete`, `host1x_wait_cdma`, `host1x_syncpt_load_min`, `host1x_syncpt_wait_check`, `host1x_channel_open`, `host1x_channel_release`, `host1x_cdma_begin`, `host1x_cdma_end`
- Event classes/templates: `host1x`
- Events record channel names, command words, gathers, job ids, slot counts, syncpoint ids/min/max values, timeouts, and completion status.

## Control flow
host1x emits open/release and CDMA begin/end events, traces push operations and gathers, then records submit/submitted/complete and wait/check phases.

## Dependencies
- Direct includes: `linux/ktime.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/ktime.h` and `linux/tracepoint.h`; payloads are supplied by host1x channel, CDMA, syncpoint, and job code.

## Integration points
Supports Tegra graphics/display driver debugging by correlating command submission with syncpoint progress.

## Risks
Command-word traces require host1x protocol knowledge; high-volume CDMA push tracing can perturb timing-sensitive graphics workloads.

## Test/build signals
Build signal is host1x tracepoint compatibility; runtime signal is `events/host1x/*` during channel submission and syncpoint waits.
