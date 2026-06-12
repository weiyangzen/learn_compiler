# Research: sources/linux/tools/perf/ui/hist.c

## Purpose
Defines perf histogram period-printing (HPP) columns, formatting, sorting, width calculation, hierarchy-format setup, and memory-stat columns shared by stdio, TUI, and GTK outputs.

## Important APIs/Data Structures
Exports global `perf_hpp__format[]` and `perf_hpp_list`, plus APIs such as `hpp__fmt`, `hpp__fmt_acc`, `hpp__fmt_mem_stat`, `perf_hpp__init`, register/unregister helpers, cancel helpers for cumulate/latency, output/sort reconciliation, width reset, hierarchy format setup, and memory-stat allocation. Key types are `struct perf_hpp_fmt`, `struct perf_hpp`, `struct perf_hpp_list`, `struct hists`, and `struct hist_entry`.

## Control Flow
Macro families generate field getters, entry printers, color printers, and sort callbacks for overhead, latency, samples, periods, weights, and memory stats. Initialization wires default fields based on `symbol_conf`. Later setup appends sort keys to output columns or vice versa, duplicates formats into hierarchy levels, and allocates hists memory-stat arrays.

## Dependencies
Depends on callchain, hist, sort, evsel/evlist, mem-events, string helpers, thread, util, math, and global symbol configuration.

## Integration Points
This is the common formatting contract consumed by `ui/stdio/hist.c`, TUI browser `hists.c`, GTK hists, and perf sort setup.

## Risks
List membership and duplicated formats must be carefully managed; unregister calls assert empty state expectations. Group-event formatting allocates temporary arrays per cell. Memory-stat paths assert totals and indices, so malformed setup can abort. Column widths interact with field separators, user widths, hierarchy, and dynamic fields.

## Test/Build Signals
Build validates macro-generated callbacks and enum indices. Runtime tests should cover default report columns, field order, event groups, cumulate callchains, latency enable/disable, memory-stat reports, hierarchy mode, user column widths, and stdio/TUI/GTK consistency.
