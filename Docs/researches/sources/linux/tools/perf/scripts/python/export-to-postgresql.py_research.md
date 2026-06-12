# Research: sources/linux/tools/perf/scripts/python/export-to-postgresql.py

## Purpose

`export-to-postgresql.py` is a `perf script` Python export backend that materializes perf trace data into a PostgreSQL database. It creates a normalized schema for events, machines, threads, command names, DSOs, symbols, branch samples, Intel PT synthesized records, context switches, and optional call/call-path data. It is designed for later SQL inspection and for consumption by `exported-sql-viewer.py`.

The script emphasizes bulk loading: perf callbacks write PostgreSQL binary COPY records into temporary files, then `trace_end()` streams those files into PostgreSQL with `COPY FROM STDIN` via `libpq`.

## Important APIs and Data Structures

The script exposes the perf database export contract through global flags and callback names:

- `perf_db_export_mode = True` asks the perf Python scripting layer to call table-style export callbacks.
- `perf_db_export_calls` and `perf_db_export_callchains` are enabled from command-line options and control `calls` and `call_paths` table generation.
- Table callbacks include `evsel_table`, `machine_table`, `thread_table`, `comm_table`, `comm_thread_table`, `dso_table`, `symbol_table`, `branch_type_table`, `sample_table`, `call_path_table`, `call_return_table`, and `context_switch_table`.
- Synthetic Intel PT data callbacks are dispatched through `synth_data(id, config, raw_buf, *x)` to `ptwrite`, `mwait`, `pwre`, `exstop`, `pwrx`, and `cbr`.
- `trace_begin()`, `trace_end()`, and `trace_unhandled()` are the lifecycle hooks used by `perf script`.

The database schema centers on `samples`. Supporting tables resolve IDs into readable metadata: `selected_events`, `machines`, `threads`, `comms`, `comm_threads`, `dsos`, `symbols`, and `branch_types`. Optional call analysis uses `call_paths` and `calls`. Intel PT sideband tables include `ptwrite`, `cbr`, `mwait`, `pwre`, `exstop`, and `pwrx`; context-switch analysis uses `context_switches`.

Views provide the user-facing API: `samples_view`, `calls_view`, `call_paths_view`, `power_events_view`, individual power event views, `context_switches_view`, and metadata views such as `symbols_view` and `threads_view`.

## Control Flow

Startup imports PySide or PySide2 Qt SQL bindings, loads `libpq.so.5` with `ctypes`, parses `dbname`, column mode (`all` or `branches`), and optional call export flags. It creates a temporary `<dbname>-perf-data` directory, connects first to the default `postgres` database, creates the target database, reconnects to that database, and builds tables plus views.

During tracing, `trace_begin()` writes placeholder ID 0 records for unknown objects and initializes optional call-path placeholders. Each perf export callback serializes one row in PostgreSQL binary COPY format with `struct.pack()` and appends it to the corresponding temporary file.

At `trace_end()`, the script streams every temporary file into its table, removes files and the temporary directory, adds primary keys and foreign keys, creates call indexes when calls are present, annotates `comms.has_calls`, drops unused synthetic-event tables, reports unhandled events, and prints completion timestamps.

## Dependencies

Runtime dependencies are PySide/PySide2 Qt SQL modules with PostgreSQL driver support, a local or reachable PostgreSQL server, and `libpq.so.5`. It also depends on `PERF_EXEC_PATH` to append perf's Python utility path, although the imported perf modules are commented out in this script. Python standard modules used include `os`, `sys`, `struct`, `datetime`, and `ctypes`.

The script assumes PostgreSQL functions and syntax such as `to_hex`, `FORMAT`, `FULL JOIN`, `COPY ... FORMAT 'binary'`, `ALTER TABLE ... ADD CONSTRAINT`, and boolean values. It assumes the user can create a database and later add constraints.

## Integration Points

The primary integration is the perf Python script engine, which calls the named lifecycle and export callbacks. The produced PostgreSQL database is intentionally aligned with `export-to-sqlite.py` and `exported-sql-viewer.py`; the viewer opens QPSQL connections and expects tables and views such as `samples`, `calls`, `call_paths`, `context_switches`, and their `_view` variants.

The optional `branches` mode changes the shape of the `samples` table and the fields written by `sample_table()`. The optional `calls` and `callchains` modes coordinate with perf's export machinery through `perf_db_export_calls` and `perf_db_export_callchains`, so a caller must pass matching options when the downstream workflow expects call graph reports.

## Risks

Database names and SQL fragments are concatenated directly from arguments; this is expected for a developer tool but makes untrusted input risky. Temporary output directory creation fails if the directory already exists, and database creation fails if the database exists. Failures after database creation can leave a partially created database or temporary directory.

The binary COPY packing formats must exactly match the table definitions and PostgreSQL binary COPY protocol. Any perf callback signature or column order change can silently corrupt imports or fail at copy time. Python 3 string conversion helpers return bytes for both server and client strings, but the function names are easy to misuse. The `libpq.so.5` dependency is hard-coded.

Power-event cleanup has coupled logic: if most power tables are empty, `power_events_view` and several tables are dropped, with `cbr` dropped only inside that branch. Consumers must tolerate missing optional tables.

## Test and Build Signals

Useful validation is an end-to-end `perf record` plus `perf script -s export-to-postgresql.py <dbname> branches calls` run against a local PostgreSQL server, followed by `psql <dbname>` queries against `samples_view`, `calls_view`, and optional power/context-switch views. Build-time signals are mostly dependency availability: PySide/PySide2 QPSQL import success, Qt PostgreSQL driver installation, PostgreSQL permission to create databases, and loadability of `libpq.so.5`.

Because this is a script callback module, syntax checking with the intended Python version catches only import and syntax issues. Behavioral tests need a real perf export stream because perf supplies the table callbacks and raw synthetic buffers.
