# Research: sources/linux/kernel/trace/trace_benchmark.h

## Purpose
`trace_benchmark.h` declares the `benchmark_event` tracepoint used to measure tracepoint write overhead.

## Important APIs/Data Structures
- `TRACE_SYSTEM benchmark` places the tracepoint under the benchmark event system.
- `BENCHMARK_EVENT_STRLEN` fixes the copied status string at 128 bytes.
- `TRACE_EVENT_FN(benchmark_event, ...)` defines an event with a string payload and `u64 delta`.
- `trace_benchmark_reg()` and `trace_benchmark_unreg()` are external callbacks invoked when the event is enabled or disabled.

## Control Flow
The header is included once normally for declarations and once by `trace/define_trace.h` when `CREATE_TRACE_POINTS` is defined in `trace_benchmark.c`. The generated tracepoint calls the registration callback on first enable and the unregistration callback on final disable. The fast assignment copies the fixed-width string into the trace entry and stores the measured delta.

## Dependencies
It depends on `<linux/tracepoint.h>` and the tracepoint code-generation convention around `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h`.

## Integration Points
- Implemented by `trace_benchmark.c`, which defines the callbacks and emits `trace_benchmark_event()`.
- Exposed through the normal trace event system as `benchmark:benchmark_event`.
- Perf and tracefs can consume the generated event like any other tracepoint event.

## Risks
- The fixed string copy always copies 128 bytes, so the producer must keep `bm_str` correctly sized.
- Registration side effects are substantial because enabling the tracepoint starts a busy measurement thread.
- The header must remain include-guarded but still include `trace/define_trace.h` outside the guard, matching tracepoint generation rules.

## Test/Build Signals
- A compile pass confirms the tracepoint macro expansion and callback declarations match `trace_benchmark.c`.
- Runtime event format should show fields `str` and `delta`, with printk format `%s delta=%llu`.
- Enabling and disabling the event should call the registration callbacks exactly at the tracepoint active transition boundaries.
