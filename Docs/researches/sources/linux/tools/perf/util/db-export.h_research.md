# Research: sources/linux/tools/perf/util/db-export.h

## Purpose
`db-export.h` declares the generic database export interface used by perf exporters. It defines the sample export payload, backend callback table, ID counters, and public helper functions that assign IDs and call backend-specific writers.

## Important APIs/Data Structures
- `struct export_sample` bundles the raw event, parsed sample, evsel, resolved address location, database IDs for related objects, symbol offsets, address-target IDs, and optional call-path ID.
- `struct db_export` contains callback function pointers for every exportable entity plus optional call-return/call-path processors and last-ID counters for each table-like entity.
- Public functions initialize/exit the exporter and export evsels, machines, threads, comms, DSOs, symbols, samples, branch types, call paths, call returns, and context switches.

## Control Flow
The header defines callback contracts; `db-export.c` owns the control flow. Backends populate selected callbacks, then call `db_export__*()` helpers as perf events are processed. Missing callbacks are allowed and make the corresponding helper an ID-assignment-only no-op.

## Dependencies
- Forward declarations for perf event, sample, address-location, thread, comm, DSO, machine, call-path, call-return, and callback processor types.
- Linux integer and list headers.

## Integration Points
- Included by database export implementations and by code that drives export from perf samples.
- `struct export_sample` is the stable handoff object between generic perf resolution and backend serialization.

## Risks
- Backend callbacks must not assume pointers outlive the export flow unless they copy needed data.
- The header exposes mutable counters and callback pointers, so users can corrupt ID allocation if they modify them mid-export.
- Symbol database IDs rely on symbol private storage being initialized by the caller's symbol setup.

## Test/Build Signals
- Compile exporters against this header to catch callback signature drift.
- Tests should instantiate a `struct db_export` with partial callbacks to confirm optional hooks are safe.
