# Research: sources/linux/drivers/gpu/drm/panthor/panthor_trace.h

## Purpose

`panthor_trace.h` defines Panthor tracepoints for GPU power state changes and job interrupt latency. It uses Linux tracepoint macros so developers can observe hardware power bitmaps and firmware job IRQ handling timing without adding ad hoc logging.

## Important APIs/Data Structures

The file declares `TRACE_SYSTEM panthor` and two trace events:

- `gpu_power_status`: a `TRACE_EVENT_FN` with register/unregister hooks `panthor_hw_power_status_register` and `panthor_hw_power_status_unregister`. It records device name plus shader, tiler, and L2 powered bitmaps.
- `gpu_job_irq`: a `TRACE_EVENT` that records device name, firmware event bitmask, and interrupt handler duration in nanoseconds.

It includes `panthor_hw.h` for the power-status hook declarations and ends with `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` as required by Linux tracepoint headers.

## Control Flow

There is no ordinary function control flow. Including this header in the trace definition translation unit expands the tracepoint definitions. Runtime code elsewhere calls generated `trace_gpu_power_status()` and `trace_gpu_job_irq()` helpers. The `TRACE_EVENT_FN` form installs hardware power-status observation hooks when the tracepoint is enabled and removes them when disabled.

## Dependencies

Dependencies are Linux tracepoint infrastructure, `struct device`, fixed-width integer types, and Panthor hardware power status hook functions from `panthor_hw.h`.

## Integration Points

The power tracepoint integrates with Panthor hardware power-status registration. The job IRQ tracepoint integrates with firmware job interrupt handling and reports how long the interrupt-side queuing path took, not the full asynchronous workqueue processing time.

## Risks

Tracepoint format fields are user-visible through tracing tooling, so renaming or changing types can break scripts. The power tracepoint register/unregister hooks must avoid heavy work and must tolerate enable/disable cycles. Duration reporting for job IRQs can be misinterpreted unless users understand it excludes deferred workqueue processing.

## Test/Build Signals

Build signals include successful trace event generation with `CREATE_TRACE_POINTS` in the owning C file. Runtime signals include entries appearing under ftrace/perf for `panthor:gpu_power_status` and `panthor:gpu_job_irq`, correct device names, nonzero bitmaps on power transitions, and plausible IRQ durations during job interrupt storms.
