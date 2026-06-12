# Research: sources/linux/drivers/base/regmap/trace.h

## Purpose

`trace.h` defines the tracepoint schema for the regmap subsystem. It gives `regmap.c` and related code a consistent vocabulary for observing single-register accesses, bulk transfers, hardware block I/O boundaries, cache mode changes, cache synchronization, async completion, and cache-drop events.

## Important APIs/Data Structures

- `DECLARE_EVENT_CLASS(regmap_reg)` captures a regmap name, register, and value for read/write/cache-read events.
- `DECLARE_EVENT_CLASS(regmap_bulk)` captures a dynamic byte buffer for bulk read/write traces.
- `DECLARE_EVENT_CLASS(regmap_block)` records register/count pairs for hardware block read/write start/done events.
- `TRACE_EVENT(regcache_sync)` records cache sync type and status strings.
- `DECLARE_EVENT_CLASS(regmap_bool)` supports `regmap_cache_only` and `regmap_cache_bypass`.
- `DECLARE_EVENT_CLASS(regmap_async)` supports async I/O completion and async wait lifecycle events.
- The header depends on `internal.h` for `regmap_name(map)`, which becomes the human-readable trace key.

## Control Flow

- This file is declarative rather than algorithmic. Callers in `regmap.c` invoke generated trace functions such as `trace_regmap_reg_write()`, `trace_regmap_bulk_read()`, `trace_regmap_hw_write_start()`, and `trace_regmap_async_complete_done()`.
- At build time, `CREATE_TRACE_POINTS` in `regmap.c` causes the tracepoint definitions here to be instantiated.
- At runtime, the trace infrastructure marshals the event fields declared here into the tracing subsystem when tracing is enabled; otherwise the callsites mostly collapse to low-overhead stubs.

## Dependencies

- Includes `<linux/tracepoint.h>` and `<linux/ktime.h>` from the tracing core.
- Includes local `internal.h` for regmap naming helpers and type visibility.
- Is paired with `#define CREATE_TRACE_POINTS` in `regmap.c`.

## Integration Points

- Directly consumed by `sources/linux/drivers/base/regmap/regmap.c`.
- Supports kernel tracing tools that inspect register traffic without changing client drivers.
- Because event classes are reused for multiple concrete events, it standardizes formatting across regmap hardware, cache, and async paths.

## Risks

- Dynamic-array events like `regmap_bulk_*` copy the traced buffer, so very chatty callsites can increase tracing overhead when enabled.
- Event field choices are part of the tracing ABI expected by tooling; changing names or semantics would break downstream consumers.
- This header is tightly coupled to `regmap.c` callsites and `internal.h` helpers, so mismatches show up as compile-time or trace-format regressions.

## Test/Build Signals

- Successful compilation requires the trace header to satisfy the kernel trace-event code generation path.
- `regmap.c` includes this header with `CREATE_TRACE_POINTS`, providing a concrete build signal that these declarations are live rather than dead metadata.
- Runtime validation comes from trace output presence and correctness when regmap operations occur.
