# Research: sources/linux/tools/perf/util/block-info.c

## Purpose
Builds and displays perf block-level reports from annotated branch cycle histograms. It turns per-symbol cycle data into block histograms and registers report columns for cycle percentages, average cycles, source ranges, DSOs, and branch counters.

## Important APIs/Data Structures
The main public APIs are `block_info__process_sym()`, `block_info__create_report()`, `block_info__free_report()`, `report__browse_block_hists()`, and `block_info__total_cycles_percent()`. `struct block_info` carries per-block symbol, range, cycle, aggregate, sparkline, branch-counter, and evsel data. `struct block_fmt` wraps `perf_hpp_fmt` for column behavior.

## Control Flow
`block_info__create_report()` allocates one `block_report` per evsel and calls `process_block_report()`. That initializes a block hists object, registers requested columns, walks regular histogram entries, and calls `block_info__process_sym()` for each symbol. `block_info__process_sym()` scans the symbol's `cycles_hist` array and creates a block hist entry for every aggregate block. Display paths use hpp callbacks to format percentages, cycle strings, source ranges, DSO names, and branch counter summaries.

## Dependencies
It depends on hist/sort infrastructure, annotation data, maps/DSOs/symbols, source-line resolution, evlists, and browser output support.

## Integration Points
The file integrates with perf report's block view. It consumes `symbol__annotation(sym)->branch->cycles_hist` produced by annotation/LBR processing and emits entries with `hists__add_entry_block()`. UI integration is through `hists__fprintf()` for stdio and `block_hists_tui_browse()` for TUI.

## Risks
The code assumes `bi->num_aggr` is nonzero when formatting average cycles; entries are only created when `num_aggr` is set, which protects normal flow. Source-line formatting depends on addr2line data and can fall back to offsets. Branch-counter arrays are indexed by block offset times counter count, so symbol-size and counter-array alignment must match.

## Test/Build Signals
Build requires annotation branch histogram fields and hpp column APIs. Runtime signals include nonempty block reports for hist entries with cycle histograms, stable sorting by first registered column, usable stdio/TUI output, and correct cleanup through `hists__delete_entries()`.
