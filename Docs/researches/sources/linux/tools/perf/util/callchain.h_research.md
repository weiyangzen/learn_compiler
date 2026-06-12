# Research: sources/linux/tools/perf/util/callchain.h

## Purpose
Declares the public callchain model and APIs used by perf recording, reporting, histograms, and sample resolution.

## Important APIs/data structures
Defines call graph modes (`CALLCHAIN_FP`, `CALLCHAIN_DWARF`, `CALLCHAIN_LBR`), output modes (`CHAIN_GRAPH_ABS`, `CHAIN_FLAT`, `CHAIN_FOLDED`), ordering, sort keys, and value modes. Main structs are `callchain_param`, `callchain_root`, `callchain_node`, `callchain_list`, `callchain_cursor_node`, and `callchain_cursor`.

## Control flow
Users initialize a `callchain_root` with `callchain_init`, append resolved cursor contents through `callchain_append`, sort through the function pointer selected by `callchain_register_param`, and free with `free_callchain`. Cursor writers call `callchain_cursor_reset`, append nodes, then `callchain_cursor_commit` before readers iterate with current/advance.

## Dependencies
Includes Linux list/rbtree primitives, `map_symbol.h`, and `branch.h`; forward declares perf objects to avoid pulling full implementations into all users.

## Integration points
Provides option parsing hooks, config hooks, sample resolving hooks, histogram append helpers, parent-list construction, branch count summarization, callchain iteration, and architecture-specific extension points.

## Risks
Several inline helpers assume initialized roots/cursors. `callchain_cursor_snapshot` aliases cursor nodes rather than deep-copying them. Build-time `HAVE_SKIP_CALLCHAIN_IDX` changes the behavior of `arch_skip_callchain_idx`.

## Test/build signals
Compilation validates header consumers across record, report, top, hist, thread, and arch code. Behavioral checks should cover cursor iteration, root initialization, and all parsing declarations matching the implementation.
