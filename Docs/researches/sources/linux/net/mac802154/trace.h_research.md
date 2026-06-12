# Research: sources/linux/net/mac802154/trace.h

## Purpose
`trace.h` declares mac802154 trace events for driver callbacks and scan results.

## Important APIs/Data Structures
- `TRACE_SYSTEM mac802154` names the trace event subsystem.
- Helper macros capture PHY name, CCA mode/options, and boolean formatting.
- Events include driver start/stop/return, channel, CCA, TX power, LBT, short/PAN/extended address, PAN coordinator, CSMA, frame retries, promiscuous mode, and scan events.
- `802154_new_scan_event` is used as the class for `802154_scan_event`.

## Control Flow
- Trace declarations expand into tracepoint prototypes and, when included by `trace.c` with `CREATE_TRACE_POINTS`, into definitions.
- Each event assigns selected fields from `ieee802154_local`, `wpan_phy_cca`, or `ieee802154_coord_desc` and formats them for trace output.

## Dependencies
- Uses Linux tracepoint macros and includes `<net/mac802154.h>` plus internal `ieee802154_i.h`.
- Ends with `TRACE_INCLUDE_PATH .`, `TRACE_INCLUDE_FILE trace`, and `<trace/define_trace.h>` for kernel trace generation.

## Integration Points
- Driver wrappers in mac802154 can trace callbacks and return values.
- Scan processing emits `trace_802154_scan_event()` when beacons are processed.

## Risks
- Trace event names begin with digits (`802154_*`), which is valid in trace macro usage but easy to mishandle in manual references.
- Field assignment macros must remain consistent with source types; changes to CCA or coord descriptor layouts can break builds.
- Trace format strings expose only selected fields, so diagnostics may need supplemental logs.

## Test/Build Signals
- Compile-time trace generation is the primary validation.
- Runtime validation is trace event presence and correct formatted output in ftrace/perf tooling.
