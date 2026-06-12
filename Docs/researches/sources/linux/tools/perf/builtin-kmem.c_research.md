# Research: sources/linux/tools/perf/builtin-kmem.c

## Purpose

`builtin-kmem.c` implements `perf kmem`, which records or analyzes kernel memory allocation tracepoints. It supports slab allocator statistics, page allocator statistics, callsite and allocation views, sorting, time filtering, live-page reporting, and summary tables.

## Important APIs and Data Structures

- Global mode flags `kmem_slab`, `kmem_page`, `alloc_flag`, `caller_flag`, `live_page`, and `time_str` control which allocator and view are analyzed.
- `struct alloc_stat` tracks slab allocation pointer/callsite stats: requested bytes, allocated bytes, hits, last allocation size, allocating CPU, and ping-pong frees.
- `struct page_stat` tracks page allocation stats by page/PFN, callsite, order, GFP flags, migration type, bytes, and alloc/free counts.
- Slab trees include `root_alloc_stat`, `root_caller_stat`, and sorted variants. Page trees include `page_live_tree`, `page_alloc_tree`, `page_caller_tree`, and sorted variants.
- Tracepoint handlers include `evsel__process_alloc_event()`, `evsel__process_free_event()`, `evsel__process_page_alloc_event()`, and `evsel__process_page_free_event()`.
- Sorting is described by `struct sort_dimension` and setup helpers for slab and page sort keys.
- Entry points are `cmd_kmem()`, `__cmd_record()`, and `__cmd_kmem()`.

## Control Flow

`cmd_kmem()` reads `kmem.default`, parses `record` or `stat` subcommands plus allocator/view options, applies the default allocator when none is selected, and either builds a `perf record` argument vector or opens the input perf.data session for analysis.

Record mode calls `cmd_record()` with high-frequency tracepoint events for selected slab and/or page allocators. Slab mode records kmalloc/kfree and kmem_cache alloc/free tracepoints, adding legacy NUMA tracepoints when the kernel exposes them. Page mode records `kmem:mm_page_alloc` and `kmem:mm_page_free` with callchains enabled.

Stat mode verifies that required tracepoints exist, initializes symbol resolution, parses time filters, installs tracepoint handlers, processes samples, sorts accumulated trees, and prints selected caller/allocation tables plus allocator summaries. Slab handlers aggregate allocation and free behavior, fragmentation, cross-NUMA allocation counts, and cross-CPU ping-pong frees. Page handlers track live pages, allocation/frees, missing frees, allocation failures, GFP flag decoding, migration types, and callsites derived from callchains.

## Dependencies

This file depends on perf sessions, evlists, evsels, trace-event parsing, symbol/machine/map/thread/callchain support, time filtering, CPU-to-NUMA mapping, rbtrees, locale formatting, regex, and Linux tracepoint field names. Page analysis relies on libtraceevent data such as `tep_get_page_size()` and `tep_print_event()`.

## Integration Points

`perf kmem record` integrates directly with `cmd_record()` by constructing a new argv. `perf kmem stat` integrates with `perf_session__set_tracepoints_handlers()` to bind named tracepoints to local handlers and with `process_sample_event()` as the generic sample callback. Symbol resolution is used to print slab callsites and page allocation callers; CPU-node mapping is used to identify cross-node slab allocations.

## Risks

Tracepoint schemas vary across kernel versions. The code explicitly handles legacy slab node tracepoints and detects whether page events expose `pfn` or `page`, but field-name drift can break handlers. Page callsite detection depends on callchains and a regex-built list of allocator functions, so missing symbols or callchains reduce attribution quality. The live-page path mutates page caller trees on free and must keep order/migration/GFP keys consistent. Several global trees and counters make the command single-session oriented.

## Test and Build Signals

Build signals include libtraceevent, symbol, callchain, cpumap, and record-command support. Functional signals include `perf kmem record --slab`, `perf kmem record --page`, `perf kmem stat --slab`, `perf kmem stat --page`, caller and allocation views, sort keys such as `frag,hit,bytes` and `page,order,migtype,gfp`, `--line`, `--raw-ip`, `--live`, and `--time`. Regression checks should cover missing tracepoints, kernels with and without legacy slab node events, page events using PFN versus page addresses, allocation failures, unmatched frees, and symbol-less callsites.
