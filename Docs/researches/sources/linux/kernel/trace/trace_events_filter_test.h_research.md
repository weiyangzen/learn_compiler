# Research: sources/linux/kernel/trace/trace_events_filter_test.h

## Purpose

`trace_events_filter_test.h` defines a synthetic trace event used by the filter startup self-test in `trace_events_filter.c`. The event provides eight integer fields, named `a` through `h`, so the filter parser and evaluator can exercise boolean expressions, nesting, negation, and short-circuit behavior over predictable scalar fields.

## Important APIs and Data Structures

- `TRACE_SYSTEM test` places the event in the `test` trace event system.
- The include guard allows normal single inclusion while supporting `TRACE_HEADER_MULTI_READ`, which is required by the trace event generation pattern.
- `TRACE_EVENT(ftrace_test_filter, ...)` declares the synthetic event.
- `TP_PROTO(int a, int b, int c, int d, int e, int f, int g, int h)` defines the event call signature.
- `TP_ARGS(a, b, c, d, e, f, g, h)` forwards all eight arguments into the trace event machinery.
- `TP_STRUCT__entry(...)` declares eight integer fields in the event record.
- `TP_fast_assign(...)` copies each argument into its matching `__entry` field.
- `TP_printk(...)` formats all eight fields for trace output.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace_events_filter_test` tell `<trace/define_trace.h>` how to locate this header during tracepoint code generation.

## Control Flow

The header is included by `trace_events_filter.c` under `CONFIG_FTRACE_STARTUP_TEST` with `CREATE_TRACE_POINTS` defined. That inclusion expands the `TRACE_EVENT` declaration into the event metadata, tracepoint helpers, and raw record type used by the self-test.

The self-test builds filters against `event_ftrace_test_filter`, creates synthetic `struct trace_event_raw_ftrace_test_filter` records, and passes those records to `filter_match_preds()`. The event declaration in this header is therefore the schema contract for the test data in `trace_events_filter.c`.

At the end of the self-test, `trace_ftrace_test_filter(1, 2, 3, 4, 5, 6, 7, 8)` may be called when the tracepoint is not enabled. That call exists to reference the generated tracepoint helper and avoid warnings from an otherwise unused generated event.

## Dependencies

The header directly includes `<linux/tracepoint.h>` and uses the kernel trace event macro framework. It depends on the including C file to define `CREATE_TRACE_POINTS` when tracepoint definitions, not just declarations, are needed.

Within the listed files, the main dependency is `trace_events_filter.c`, which includes this header only for startup filter tests. The generated symbols consumed there include `event_ftrace_test_filter`, `struct trace_event_raw_ftrace_test_filter`, `trace_ftrace_test_filter_enabled()`, and `trace_ftrace_test_filter()`.

## Integration Points

- Provides the test event schema for the filter parser/evaluator startup test.
- Supplies event fields that map one-to-one with filter expressions such as `a == 1 && b == 1`.
- Integrates with trace event code generation through `<trace/define_trace.h>`.
- Uses the standard trace event format so the same field definition and lookup path used by real events is exercised by the filter test.

## Risks

- The header depends on being found through `TRACE_INCLUDE_PATH .`; moving the file or changing the include path would break trace event generation.
- Field names are deliberately single letters. The self-test's short-circuit instrumentation checks field names by first character, so renaming fields would require matching updates in `trace_events_filter.c`.
- Any change to field type, order, or count would alter the generated raw record layout and invalidate the synthetic test records.
- Because this is a trace event header, include guard and `TRACE_HEADER_MULTI_READ` handling must remain compatible with the trace macro expansion model.

## Test and Build Signals

- Build coverage occurs when `CONFIG_FTRACE_STARTUP_TEST` enables the include from `trace_events_filter.c`.
- Successful runtime coverage is reported by the filter self-test printing `Testing ftrace filter: OK`.
- The generated event also exercises field definition and field lookup because filters are compiled against `event_ftrace_test_filter`.
- Failures in this header's schema typically surface as compile errors for generated trace event symbols or as filter self-test failures involving fields `a` through `h`.
