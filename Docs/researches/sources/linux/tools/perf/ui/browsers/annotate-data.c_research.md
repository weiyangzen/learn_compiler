# Research: sources/linux/tools/perf/ui/browsers/annotate-data.c

## Purpose
Implements the TUI browser for annotated data types, showing per-field memory access overhead in a foldable type tree.

## Important APIs/Data Structures
Defines `struct browser_entry`, `struct annotated_data_browser`, entry collection/deletion helpers, tree navigation helpers, browser callbacks (`browser__seek`, `browser__refresh`, `browser__write`), fold/unfold operations, and public `hist_entry__annotate_data_tui`.

## Control Flow
The entry collector recursively converts `annotated_member` trees into `browser_entry` nodes, summing histogram data per member byte and per event. The browser displays a header, renders rows with fold signs, overhead columns, offsets, sizes, and field/type names, then handles navigation plus `e`/`E` fold toggles. Visible-entry counts are updated up the parent chain and asserted against a recount.

## Dependencies
Depends on generic `ui_browser`, helpline/key/UI modules, annotated data/type histograms, evsel groups, hist entries, and `symbol_conf` display options.

## Integration Points
Called from perf annotate/hist workflows when data-type annotation is requested for a hist entry with `he->mem_type`.

## Risks
Memory cleanup only walks top-level entries even though child entries are allocated recursively, so ownership needs careful review. `browser__write_overhead` initializes `nr_samples` to zero and does not copy `hist->nr_samples`, making sample-count mode suspicious. Fold state and visible counts must stay synchronized for navigation correctness.

## Test/Build Signals
Build signal is compilation with annotate-data support. Runtime signals include fold/unfold working, group event columns lining up, and percent/period/sample displays matching type histograms.
