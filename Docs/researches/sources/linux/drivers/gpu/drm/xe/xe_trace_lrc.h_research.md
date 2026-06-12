# Research: sources/linux/drivers/gpu/drm/xe/xe_trace_lrc.h

## Purpose
Declares the tracepoint used to observe logical ring context timestamp updates.

## Important APIs/Data Structures
- `xe_lrc_update_timestamp` records the LRC pointer, old timestamp, new `ctx_timestamp`, fence-context name, and device identifier.
- `__dev_name_lrc()` derives the device from the LRC fence context GT.

## Control Flow
At a call site, the old timestamp is passed explicitly and the new value is read from the LRC in `TP_fast_assign()`. The event formats both values with the LRC identity and fence-context name.

## Dependencies
Uses Linux tracepoints, `xe_gt_types.h`, `xe_lrc.h`, and `xe_lrc_types.h`. It dereferences `lrc->fence_ctx.gt`, `lrc->fence_ctx.name`, and `lrc->ctx_timestamp`.

## Integration Points
The generated hook supports debugging context timestamp maintenance in LRC code. It is instantiated by `xe_trace_lrc.c`.

## Risks
Trace correctness depends on callers passing the timestamp value before mutation. The event reads LRC fields directly and requires the LRC to remain valid while tracing.

## Test/Build Signals
Build signal is successful trace generation. Runtime signal is visible timestamp transition records when LRC timestamp updates occur.
