# Research: sources/linux/tools/perf/util/db-export.c

## Purpose
`db-export.c` provides a generic export layer for writing perf analysis data to database-oriented backends. It assigns stable monotonically increasing IDs to evsels, machines, threads, comms, DSOs, symbols, samples, call paths, call returns, branch types, and context switches, then invokes backend callbacks supplied in `struct db_export`.

## Important APIs/Data Structures
- Lifecycle: `db_export__init()` zeroes exporter state; `db_export__exit()` frees the call-return processor.
- Entity exporters include `db_export__evsel()`, `db_export__machine()`, `db_export__thread()`, `db_export__comm()`, `db_export__exec_comm()`, `db_export__comm_thread()`, `db_export__dso()`, and `db_export__symbol()`.
- `db_export__sample()` exports a fully resolved perf sample and fills `struct export_sample`.
- `db_export__branch_types()`, `db_export__call_path()`, `db_export__call_return()`, and `db_export__switch()` export derived branch/call/context-switch entities.
- Internal helpers resolve IDs from `addr_location`, build call path trees from callchains, and export related thread/comm rows in dependency order.

## Control Flow
Each entity export first checks whether the object already has a db ID. If not, it assigns the next ID and calls the corresponding backend callback when present. Sample export ensures the evsel, machine, main thread, current thread, comms, DSOs, symbols, optional call path, and optional branch target location are exported before the sample callback runs.

Callchain export temporarily forces caller-order callchain resolution so the call path tree is built from root to leaf. Context-switch export resolves the two participating threads, suppresses switches where both sides are unknown or idle-only, then emits out/in thread and comm IDs with flags.

## Dependencies
- Perf object models: evsel, machine, thread, comm, DSO, symbol, map, event, callchain, call-path, and thread-stack.
- Backend storage is abstracted through function pointers in `struct db_export`.

## Integration Points
- Used by database export tools such as perf script/report export backends.
- Cooperates with `thread_stack__process()` when call-return processing is enabled.
- Uses symbol private storage for symbol database IDs.
- Branch type names mirror `PERF_IP_FLAG_*` flags also produced by hardware and synthesized traces such as CoreSight ETM.

## Risks
- Backend callbacks must tolerate dependency ordering and repeated no-op exports.
- Unknown symbols are synthesized and inserted into DSOs, which can affect later symbol iteration.
- `callchain_param.order` is a global setting temporarily changed during call path export; it must be restored on all paths.
- Context-switch suppression can hide events if thread/comm resolution was incomplete.
- ID counters are in-memory only and assume one exporter instance per output database.

## Test/Build Signals
- Unit-style tests should verify ID assignment is stable, idempotent, and dependency ordered.
- Integration tests should export samples with unresolved symbols, callchains, branch target locations, call returns, and CPU-wide context switches.
- Backend tests can install callbacks that assert parent rows are exported before child rows.
