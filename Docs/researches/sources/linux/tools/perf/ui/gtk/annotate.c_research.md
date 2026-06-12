# Research: sources/linux/tools/perf/ui/gtk/annotate.c

## Purpose
Provides GTK rendering for annotated disassembly/source views for selected histogram symbols.

## Important APIs/Data Structures
Public APIs are `hist_entry__gtk_annotate` and `perf_gtk__show_annotations`. Internal column IDs represent overhead, offset, and line text. It consumes `struct map_symbol`, `struct evsel`, `struct annotation`, `struct disasm_line`, and GTK list/tree widgets.

## Control Flow
`hist_entry__gtk_annotate` calls `symbol__gtk_annotate`, which disassembles with `symbol__annotate`, computes percentages, creates or reuses the GTK context/window, adds a notebook page, and fills a scrolled list. Each disassembly line gets markup for percent color, object offset, and escaped source/disassembly text. `perf_gtk__show_annotations` shows the collected pages and enters `gtk_main`.

## Dependencies
Depends on GTK, perf annotation/disassembly utilities, evsel groups, DSO warning state, symbols/maps, helpline errors, and GTK context helpers.

## Integration Points
Used by GTK histogram browsing when a user annotates a selected hist entry. Shares the process-global `pgctx` context with GTK hist windows.

## Risks
The code frees disassembly lines after populating the GTK store, so later annotation reuse requires regeneration. It installs process signal handlers. Percent markup depends on histogram availability and event-group iteration. A failed annotation marks the DSO as warned and suppresses repeat attempts.

## Test/Build Signals
Build requires GTK2 and annotation/disassembly support. Runtime signals include opening annotate tabs, grouped-event percent columns, escaped source text, correct color markup, and clean GTK context teardown.
