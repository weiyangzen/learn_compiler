# Research: sources/linux/include/trace/events/fsi.h

## Purpose
`fsi.h` defines core FSI bus tracepoints for master read/write operations, scan/break control, slave discovery, invalid CFAM IDs, and FSI device initialization.

## Important APIs/data structures
- `TRACE_SYSTEM` is `fsi`.
- Trace events: `fsi_master_read`, `fsi_master_write`, `fsi_master_rw_result`, `fsi_master_break`, `fsi_master_scan`, `fsi_master_unregister`, `fsi_slave_init`, `fsi_slave_invalid_cfam`, `fsi_dev_init`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events carry master index, link, slave id, address, size, data, return code, CFAM id, and device engine/vendor/version fields.

## Control flow
FSI master code emits request events before read/write/break/scan actions, records result status after master transfers, and emits slave/device initialization events during bus enumeration.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Depends on `linux/tracepoint.h` and FSI core data passed by drivers; generated trace definitions are emitted through `trace/define_trace.h`.

## Integration points
Integrated with FSI master drivers and FSI device enumeration paths so board bring-up can trace bus transactions and discovery failures.

## Risks
Incorrect master/link/id fields make multi-link debugging misleading; result events must match request events to reconstruct failing transfers.

## Test/build signals
Compile-time validation checks tracepoint prototypes against FSI call sites; runtime validation is enabling `events/fsi/*` while scanning or issuing FSI transfers.
