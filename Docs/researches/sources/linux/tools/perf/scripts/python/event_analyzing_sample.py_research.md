# Research: sources/linux/tools/perf/scripts/python/event_analyzing_sample.py

## Purpose

`event_analyzing_sample.py` is a Python perf script example that stores generic and PEBS sample data in SQLite and prints grouped summaries.

## Important APIs/Data Structures

It imports `perf_trace_context` and `EventClass`. A global SQLite connection writes to `/dev/shm/perf.db`. Functions include `trace_begin`, `process_event`, `insert_db`, `trace_end`, `num2sym`, `show_general_events`, `show_pebs_ll`, and `trace_unhandled`.

## Control Flow

`trace_begin()` creates `gen_events` and `pebs_ll` tables. `process_event()` extracts sample attributes, raw buffer, command, event name, DSO, and symbol, creates an event object with `create_event()`, and inserts it. `trace_end()` prints grouped summaries and closes the database.

## Dependencies

It uses Python `math`, `sqlite3`, and local perf trace utilities under `PERF_EXEC_PATH`. It assumes `/dev/shm` is available and writable.

## Integration Points

The script is run by `perf script -s` for non-tracepoint sample analysis. It demonstrates using raw sample buffers and the event class library for PEBS load-latency data.

## Risks

Database path is fixed and can overwrite or mix prior runs. Raw-buffer layout detection is heuristic. Large traces can still be expensive despite using tmpfs. The script imports unused modules and is primarily an example.

## Test/Build Signals

Run on perf data with generic samples and optionally PEBS load-latency samples. Expected output reports record counts and grouped histograms for commands, symbols, DSOs, DSE, and latency.
