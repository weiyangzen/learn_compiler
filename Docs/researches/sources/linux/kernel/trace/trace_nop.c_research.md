# Research: sources/linux/kernel/trace/trace_nop.c

## Purpose

This file defines the minimal `nop` tracer. It performs no tracing work but provides a baseline tracer and a small tracer-option callback example used by the tracing subsystem and selftests.

## Important APIs and Data Structures

- `TRACE_NOP_OPT_ACCEPT` and `TRACE_NOP_OPT_REFUSE` define two test option bits.
- `nop_opts` lists trace options exposed through `trace_options`.
- `nop_flags` holds the option state for the tracer.
- `nop_trace_init()`, `nop_trace_reset()`, `start_nop_trace()`, and `stop_nop_trace()` are no-op lifecycle callbacks.
- `nop_set_flag()` accepts one option and rejects the other with `-EINVAL`.
- `struct tracer nop_trace` is the exported tracer descriptor.

## Control Flow

When selected, `nop_trace_init()` stores the trace array in `ctx_trace` and calls an empty start helper. Reset calls an empty stop helper. Option writes are routed to `nop_set_flag()`: `test_nop_accept` succeeds and lets the trace core update the flag value, while `test_nop_refuse` returns `-EINVAL` so the core rejects the change.

## Dependencies

The file depends on module/ftrace headers and trace core definitions from `trace.h`. The selftest callback is compiled only under `CONFIG_FTRACE_SELFTEST`.

## Integration Points

`nop_trace` integrates with the trace core as a tracer named `nop`, allows trace instances, exposes custom tracer flags, and optionally links to `trace_selftest_startup_nop`. It is typically the fallback/default tracer when no active tracer is selected.

## Risks

- Because the tracer intentionally does nothing, any future behavior added here should avoid disturbing its role as the safe baseline tracer.
- `ctx_trace` is assigned but otherwise unused in this file, so relying on it for state would require additional synchronization and lifecycle handling.

## Test and Build Signals

Build should produce the `nop_trace` descriptor. Runtime signals include selecting `nop`, seeing the test options in `trace_options`, successful setting of `test_nop_accept`, failed setting of `test_nop_refuse`, and optional ftrace selftest success.
