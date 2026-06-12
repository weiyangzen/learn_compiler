# Research: sources/linux/tools/perf/util/scripting-engines/trace-event-python.c

## Purpose

This file implements the Python scripting engine used by `perf script`. It embeds CPython, loads a user script, exposes the current perf scripting context through a Python capsule, converts perf samples and tracepoint payloads into Python tuples/dictionaries, and invokes Python handlers such as `trace_begin`, `trace_end`, tracepoint-specific `<system>__<event>` callbacks, `process_event`, stat callbacks, throttle callbacks, context switch callbacks, and AUX trace error callbacks.

It also supports a database-export mode driven by Python globals (`perf_db_export_mode`, `perf_db_export_calls`, and `perf_db_export_callchains`). In that mode the scripting engine routes perf data through `db_export` callbacks and calls Python table handlers such as `evsel_table`, `machine_table`, `sample_table`, `call_path_table`, and `context_switch`.

## Important APIs/Data Structures

- `struct tables` wraps `struct db_export` plus cached Python handler objects for every export table and a `db_export_mode` flag.
- `tables_global` is the single engine-wide export state used by event, switch, and teardown paths.
- `python_scripting_ops` is the exported `struct scripting_ops` instance registered for the Python engine. Its callbacks include `start_script`, `stop_script`, `process_event`, `process_switch`, `process_stat`, `process_stat_interval`, `process_auxtrace_error`, `process_throttle`, and `generate_script`.
- `get_handler()`, `call_object()`, and `try_call_object()` are the central Python callback lookup/invocation helpers.
- `get_perf_sample_dict()` builds the rich Python dictionary for generic events and the optional extra `perf_sample_dict` tracepoint argument.
- `python_process_callchain()`, `python_process_brstack()`, and `python_process_brstacksym()` translate callchains and branch stacks into Python lists of dictionaries.
- `python_export_*()` functions are `db_export` adapters that convert perf database rows into Python tuples.
- Under `HAVE_LIBTRACEEVENT`, tracepoint-specific helpers parse `tep_event` fields, define symbolic/flag values, and generate skeleton Python scripts.

## Control Flow

Startup begins in `python_start_script()`: it stores the session in `scripting_context`, builds Python `argv`, appends the `perf_trace_context` init function, initializes CPython, opens and executes the script file, runs `run_start_sub()`, and configures database export handlers through `set_table_handlers()`. `run_start_sub()` captures `__main__`, installs `perf_script_context`, and calls `trace_begin` if present.

Sample handling enters `python_process_event()`. The function updates the shared scripting context, then dispatches tracepoints to `python_process_tracepoint()`. Non-tracepoint samples either go to `db_export__sample()` when database export mode is active or to `python_process_general_event()`, which calls the script's `process_event(dict)` handler with a dictionary produced by `get_perf_sample_dict()`.

Tracepoint handling is conditional on libtraceevent. `python_process_tracepoint()` finds the `tep_event`, computes the handler name as `<system>__<event>`, defines flag/symbol metadata on first use, builds common fields and event-specific fields from raw sample data, and calls either the tracepoint-specific handler or `trace_unhandled`. If the Python function accepts one extra argument, the complete perf sample dictionary is appended.

Database export mode initializes `db_export`, optionally creates call-return/call-path processors, reserves per-symbol private storage for symbol database IDs, then wires only the Python table handlers that exist. Later `python_export_*()` callbacks emit fixed-position tuples into those handlers.

Shutdown flows through `python_stop_script()`: it calls `trace_end`, exits `db_export`, decrefs cached module/dict objects, and finalizes CPython.

## Dependencies

This file depends heavily on CPython's C API and, conditionally, libtraceevent (`event-parse.h`). Perf-side dependencies include sample parsing data structures, callchain cursor resolution, threads, maps, DSOs, symbols, memory data-source decoding, branch metadata, stat/count data, AUX trace reporting, and the `db_export` subsystem.

It uses `scripting_context` from the broader perf scripting layer and assumes `PyInit_perf_trace_context()` is provided by another compilation unit. It also relies on build-time feature macros such as `HAVE_LIBTRACEEVENT` and platform word-size behavior when creating Python integers.

## Integration Points

- Registered through `python_scripting_ops` into the perf scripting framework.
- Consumes `struct perf_session`, `struct perf_sample`, `struct evsel`, `struct addr_location`, and switch/stat/AUX events provided by the perf event-processing pipeline.
- Exposes `perf_trace_context` and `perf_script_context` to Python scripts.
- Integrates with libtraceevent for tracepoint format decoding and generated handler skeletons.
- Integrates with `db_export` for report/export scripts that model perf data as relational tables.
- Uses symbol, map, DSO, callchain, branch stack, register, and memory-source helpers to enrich Python-facing data.

## Risks

- Many allocation failures call `Py_FatalError`, so script/runtime problems often terminate the process rather than returning recoverable errors.
- Python reference ownership is subtle: tuple setters steal references, dictionary setters do not, and this file uses local helpers to manage the difference.
- `events_defined` in `python_process_tracepoint()` is a local bitmap, so its "first use" symbol-definition gating resets each call; this can lead to repeated metadata definitions rather than true process-wide once-only behavior.
- Dynamic tracepoint field handling mutates `field->flags` by clearing `TEP_FIELD_IS_STRING` for non-printable arrays, which may have effects if the same parsed format structure is reused.
- Handler arity probing assumes Python functions expose a `__code__.co_argcount`; callable objects without that shape are treated as having zero extra args.
- The engine uses global CPython and global table state, so it is not structured for multiple independent Python scripting engines in one process.
- Without libtraceevent, tracepoint processing and Python script generation degrade to stderr messages rather than full functionality.

## Test/Build Signals

- Build requires Python headers/libraries and the perf scripting build path that supplies `PyInit_perf_trace_context`.
- Tracepoint decoding and generated scripts require `HAVE_LIBTRACEEVENT`; otherwise tracepoints are explicitly unsupported.
- Useful runtime signals include successful script execution, invocation of `trace_begin`/`trace_end`, correct handler lookup for tracepoints and `process_event`, and lack of `PyErr_Print` followed by fatal handler errors.
- Database export can be smoke-tested with scripts defining `perf_db_export_mode = True` and table handlers, verifying that branch types and sample rows are emitted.
- Callchain, branch stack, register, data-source, and synthetic-event fields should be tested with perf data that actually contains those sample attributes.
