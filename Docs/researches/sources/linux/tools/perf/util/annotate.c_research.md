# Research: sources/linux/tools/perf/util/annotate.c

## Purpose
This file is the central implementation of perf's annotation pipeline. It accumulates samples per symbol and event, accounts branch-cycle and branch-counter data, disassembles symbols, calculates percentages, renders annotated source/disassembly for tty and file output, parses annotation configuration, resolves typed memory accesses, and computes basic-block paths.

## Important APIs/data structures
Public APIs include `symbol__annotate()`, `symbol__annotate2()`, `symbol__calc_percent()`, `hist_entry__annotate_printf()`, `hist_entry__tty_annotate()`, `hist_entry__tty_annotate2()`, `hist_entry__get_data_type()`, `annotate_get_insn_location()`, `annotate_calc_pcrel()`, `annotate_get_basic_blocks()`, and annotation locking/lifetime helpers. Important data structures include `annotated_source`, `annotation_line`, `disasm_line`, `sym_hist`, `cyc_hist`, `annotated_branch`, `annotation_options`, `annotated_op_loc`, and `annotated_basic_block`.

## Control flow
Samples enter through `addr_map_symbol__inc_samples()` or `hist_entry__inc_addr_samples()`, which allocate symbol histograms and update sample/period counts keyed by event and symbol offset. Branch samples enter through `addr_map_symbol__account_cycles()`, which stores longest-block cycles and branch counters. Annotation display calls `symbol__annotate()` to find the thread architecture and disassemble the symbol, then `symbol__calc_percent()` and optionally `symbol__annotate2()` to compute IPC, jump-source counts, indexes, and widths. Rendering flows through `hist_entry__annotate_printf()` or `annotation_line__write()`. Data-type lookup annotates the containing symbol, finds the matching `disasm_line`, extracts operand locations, calls `find_data_type()`, and retries fused previous instructions when the architecture allows it. Basic-block discovery uses BFS over disassembly lines and jump targets.

## Dependencies
This implementation touches most perf utility layers: disassembly, architecture registry, maps, symbols, DSOs, srcline, debuginfo, evsel/evlist/hists, branch data, block ranges, UI/color, config parsing, BPF helpers, sharded mutexes, hashmaps, and DWARF register mapping. It also depends on `annotate-data.c` for data-type resolution.

## Integration points
Architecture files feed this code through `arch__find()`, instruction tables/callbacks, operand syntax fields, fusion callbacks, and optional `update_insn_state`. Disassembler backends populate `notes->src->source`. UI and tty paths consume `annotation_line__write()` and `hist_entry__annotate_printf()`. Data-type annotation links hist entries to `annotated_data_type` and updates type histograms when configured.

## Risks
The file is highly stateful: symbol-private annotation storage, global `annotate_opts`, `ann_data_stat`, `ann_insn_stat`, and a single-threaded debuginfo cache all require careful lifecycle control. `hist_entry__get_data_type()` asserts single-threaded access for the cache. Operand parsing is syntax-sensitive and strongest for x86/PowerPC. Basic-block traversal uses simple conditional-jump detection by excluding names containing `jmp`, which can miss architecture nuances. Memory ownership is spread across annotation lines, histograms, hashmap entries, debuginfo, and generated type-hash entries.

## Test/build signals
Build should cover tty/TUI-capable and no-UI configurations, multiple disassembler backends, libdw on/off, and branch-counter support. Runtime validation should include sample accumulation, grouped events, percent modes, source-line summaries, jump arrows, IPC/cycle columns, branch counters, annotation dumps, typed data comments, fused instruction retry, PC-relative addressing, stack/canary pseudo-types, and basic-block path extraction.
