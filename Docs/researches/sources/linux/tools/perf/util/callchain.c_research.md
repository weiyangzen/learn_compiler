# Research: sources/linux/tools/perf/util/callchain.c

## Purpose
Implements perf call graph option parsing, callchain cursor management, aggregation into callchain trees, sorting for display, formatting of callchain values, branch-count summaries, and deferred callchain merging.

## Important APIs/data structures
Exports `callchain_param`, `callchain_param_default`, `dwarf_callchain_users`, parser entry points, `callchain_append`, `callchain_merge`, cursor helpers, reporting formatters, and sample integration helpers. The core data model is `struct callchain_root` containing a radix-like tree of `struct callchain_node` objects. Each node owns ordered `struct callchain_list` frames and red-black child trees.

## Control flow
Record and report options are parsed into global or caller-provided `callchain_param` instances. Samples are resolved into a TLS `callchain_cursor`; `callchain_append` commits the cursor, walks existing nodes, splits partial matches, or adds children, then updates hit/count totals. Sorting converts input child trees into output rbtrees according to flat, folded, absolute graph, or relative graph mode.

## Dependencies
Uses perf symbol, map, thread, hist, branch, record, and machine helpers, plus Linux list/rbtree utilities and pthread TLS.

## Integration points
Called from record option parsing, perf config, thread callchain resolution, hist entry accumulation, TUI/report formatting, and deferred user-callchain handling.

## Risks
Global `callchain_param` affects comparisons and formatting. Tree splitting and branch statistics rely on cursor position invariants. TLS allocation failures degrade sample processing. Deferred callchain merge replaces `sample_orig->callchain` and leaves ownership expectations to callers.

## Test/build signals
Build requires the perf util graph, branch, symbol, and thread modules. Useful tests include parsing `--call-graph`, comparing folded/flat/graph output, branch flag counts, DWARF/LBR selection, and deferred callchain merge cases.
