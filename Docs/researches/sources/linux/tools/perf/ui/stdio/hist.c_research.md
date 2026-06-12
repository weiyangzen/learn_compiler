# Research: sources/linux/tools/perf/ui/stdio/hist.c

## Purpose
Prints perf histogram data, headers, hierarchy entries, callchains, block entries, and event stats to stdio.

## Important APIs/Data Structures
Exports `hists__fprintf_headers`, `hists__fprintf`, `events_stats__fprintf`, and `__hist_entry__snprintf`. It uses `struct hist_entry`, `struct hists`, `struct perf_hpp`, `struct perf_hpp_fmt`, callchain nodes/lists, and `events_stats`.

## Control Flow
Header functions print standard or hierarchy column headers from HPP formats. `hists__fprintf` resets widths, applies user widths, prints headers, allocates a line buffer, iterates rb-tree histogram entries including hierarchy children, filters by percent, prints entries, optionally prints callchains, and reports missing hierarchy children. Callchain helpers support graph, flat, and folded modes and remaining-hit rows.

## Dependencies
Depends on callchain, event names, hist/map/symbol/sort/thread/block-info utilities, srcline, string helpers, zalloc, and global `symbol_conf`/`callchain_param`.

## Integration Points
Used for stdio report output, file dumps from TUI, and consistency with HPP definitions from `ui/hist.c`.

## Risks
Formatting logic has many global-mode branches: hierarchy, block, individual block, field separator, color, cumulate callchain, print limits, and verbose maps. Line-buffer sizing depends on width calculations. Static remaining-hit symbol state is initialized/freed per print.

## Test/Build Signals
Runtime signals include correct `perf report --stdio`, hierarchy output, callchain graph/flat/folded modes, field separators, max rows/cols, min-percent filtering, block reports, and events statistics.
