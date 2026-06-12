# Research: sources/linux/tools/perf/scripts/python/export-to-sqlite.py

## Purpose

`export-to-sqlite.py` exports perf trace data into a SQLite database using Qt SQL bindings. It is the SQLite counterpart to `export-to-postgresql.py`, with nearly the same logical schema and views, but it writes rows directly through prepared `QSqlQuery` statements inside a transaction instead of staging PostgreSQL COPY files.

The resulting database is intended for direct `sqlite3` inspection and for GUI exploration through `exported-sql-viewer.py`.

## Important APIs and Data Structures

The key perf integration globals are `perf_db_export_mode`, `perf_db_export_calls`, and `perf_db_export_callchains`. Command-line parsing accepts a database filename, `all` or `branches` column mode, optional `calls`, optional `callchains`, and optional `pyside-version-1`.

Database tables include the common perf export entities: `selected_events`, `machines`, `threads`, `comms`, `comm_threads`, `dsos`, `symbols`, `branch_types`, and `samples`. Optional `call_paths` and `calls` tables support call graph reports. Synthetic and sideband data are stored in `ptwrite`, `cbr`, `mwait`, `pwre`, `exstop`, `pwrx`, and `context_switches`.

Prepared `QSqlQuery` objects such as `evsel_query`, `sample_query`, `call_query`, and `context_switch_query` are the insertion API. `bind_exec()` converts values to strings, binds the first `n` values, and executes. `sample_table()` has special logic in `branches` mode to skip period, weight, transaction, and data source fields not present in the reduced schema.

## Control Flow

Startup imports PySide2 when available, otherwise PySide, then appends the perf trace utility path from `PERF_EXEC_PATH`. It rejects existing database files, opens a `QSQLITE` connection, disables journaling, and creates tables and views inside an initial transaction.

The script probes whether SQLite supports `printf()` and uses `emit_to_hex()` to decide whether views can show hexadecimal values or must expose raw numeric values. It then prepares insert statements for all tables that may receive perf callbacks.

`trace_begin()` starts the long write transaction and inserts ID 0 unknown placeholder rows. Perf callback functions insert exported records as tracing proceeds. `trace_end()` ends the transaction, creates call indexes and `comms.has_calls` when needed, drops unused optional tables and views, reports unhandled events, and prints `Done`.

## Dependencies

The script depends on PySide or PySide2 Qt SQL bindings with SQLite driver support. It expects `PERF_EXEC_PATH` to be set so the perf Python utility path can be added. Standard library dependencies are `os`, `sys`, `struct`, and `datetime`.

The schema is SQLite-specific in several places: `transaction` is named `transaction_`, booleans are stored as integers in sideband tables, `printf()` is feature-probed, and IPC calculations use SQLite `ROUND()` and `CAST(... AS FLOAT)`.

## Integration Points

Perf integrates through the same table callback names as the PostgreSQL exporter. The generated SQLite file integrates with `exported-sql-viewer.py`, which detects SQLite by checking for the `SQLite format 3` file header and opens a `QSQLITE` connection.

The viewer and any SQL scripts depend on stable view names such as `samples_view`, `calls_view`, `call_paths_view`, `power_events_view`, and `context_switches_view`. Optional reports require the corresponding tables to exist; this exporter may drop empty optional tables at the end.

## Risks

Direct binding through Qt uses `str(xx)` for every value, so type conversion relies on SQLite affinity and Qt driver behavior. The database is created with `PRAGMA journal_mode = OFF` for speed, which improves export performance but reduces resilience if the process is interrupted. Existing database filenames are refused rather than overwritten.

The `branches` mode must remain synchronized among the table definition, insert statement, and `sample_table()` slicing. The code uses broad `except` blocks for feature detection and import fallback, which can hide dependency or SQL errors until later.

The power-event cleanup can remove tables that downstream users may expect, depending on captured data. The import comments mention PostgreSQL Qt packages in the SQLite install examples, so packaging guidance may be stale or confusing.

## Test and Build Signals

A practical test is `perf record -e intel_pt//u ...` followed by `perf script -s export-to-sqlite.py <db> branches calls`, then `sqlite3 <db>` queries for `.tables`, `.schema samples_view`, and selected rows from `samples_view`, `calls_view`, and `power_events_view` when present.

Dependency checks include successful import of PySide/PySide2 Qt SQL modules, availability of the `QSQLITE` driver, and a set `PERF_EXEC_PATH`. Syntax-only testing is insufficient because perf supplies callback invocations and raw synthetic data buffers.
