# Research: sources/linux/tools/perf/builtin-evlist.c

## Purpose

`builtin-evlist.c` implements `perf evlist`, which prints the event selectors recorded in a perf.data file or pipe. It is a small inspection command used to see event names, attributes, frequencies, group layout, and tracepoint fields.

## Important APIs and Data Structures

- `process_header_feature()` is a pipe-mode feature callback that sets `session_done` after the header feature is seen.
- `__cmd_evlist()` owns the perf.data open path, creates a `perf_session`, optionally processes pipe events, iterates `session->evlist`, and prints each `evsel`.
- `struct perf_attr_details` controls output detail flags: frequency, verbose attributes, event groups, force, and trace fields.
- `cmd_evlist()` defines and validates options: `--input`, `--freq`, `--verbose`, `--group`, `--force`, and `--trace-fields`.

## Control Flow

`cmd_evlist()` parses options and rejects incompatible combinations where `--group` is mixed with verbose or frequency output. It then calls `__cmd_evlist()` with the selected input file.

`__cmd_evlist()` creates a read-mode `perf_data` and initializes a `perf_tool` with attribute and feature handlers needed for pipe mode. After `perf_session__new()`, it processes events if the input is a pipe so attributes are available. It then iterates the evlist, calls `evsel__fprintf()` for each selector, tracks whether tracepoints or event groups were present, prints helpful follow-up tips when those details were hidden, and deletes the session.

## Dependencies

This file depends on perf's event list/session stack: `util/evlist.h`, `util/evsel.h`, `util/evsel_fprintf.h`, `util/session.h`, `util/data.h`, `util/tool.h`, `util/parse-events.h`, and parse-options. It uses global `input_name` and `session_done` from the broader perf command framework.

## Integration Points

`perf evlist` integrates with perf.data readers through `perf_session__new()` and with event selector formatting through `evsel__fprintf()`. Its output flags are passed through `struct perf_attr_details`, which is shared with the evsel formatting layer. Pipe support relies on `perf_event__process_attr()` filling the evlist before printing.

## Risks

The command is read-only, but pipe handling depends on early termination through `session_done`; callback changes can make pipe inputs hang or miss attributes. The `--group` compatibility check rejects verbose and frequency detail because those format modes are mutually exclusive in the formatter. Tracepoint and group tips are heuristic and depend on correctly detecting `PERF_TYPE_TRACEPOINT` and non-leader evsels.

## Test and Build Signals

Build signals are successful compilation with perf session, data, and evsel formatting utilities. Functional signals include listing events from a normal perf.data file, listing events from a pipe, showing tracepoint fields with `--trace-fields`, showing group information with `--group`, showing verbose attrs with `--verbose`, and rejecting `--group --verbose` or `--group --freq`.
