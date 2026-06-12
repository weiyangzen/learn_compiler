# Research: sources/linux/tools/perf/util/srcline.c

## Purpose

`srcline.c` resolves instruction addresses to source file and line strings, manages inline-frame lists, and caches resolved source-line and inline data in red-black trees. It provides perf report and annotation code with human-readable locations for sampled instructions.

## Important APIs and Data Structures

Public APIs include `get_srcline()`, `__get_srcline()`, `get_srcline_split()`, `zfree_srcline()`, `srcline_from_fileline()`, `addr2line_configure()`, inline-list helpers, `new_inline_sym()`, `dso__parse_addr_inlines()`, and cached-tree operations for source lines and inline nodes. Key data structures are `struct srcline_node`, `struct inline_node`, and `struct inline_list`.

## Control Flow

Source-line resolution filters unsuitable DSO names, chooses an addr2line backend order in `addr2line()`, and tries libdw, LLVM, libbfd, and command-based addr2line depending on build support and configuration. On success, file and line are formatted as `file:line`. On repeated failure, the DSO's source-line support is disabled after `A2L_FAIL_LIMIT` failures. Inline resolution allocates an `inline_node`, asks addr2line backends to unwind inline frames into a list, and orders frames according to callchain order.

## Dependencies

The file depends on DSO, symbol, callchain, addr2line, libbfd, libdw, LLVM, debug, and utility helpers, plus Linux string, zalloc, list, and rbtree facilities.

## Integration Points

Histogram sort keys call `hist_entry__srcline()` through `sort.c`. Annotation and callchain code use inline nodes and fake inline symbols. DSO objects own source-line capability flags, addr2line state, cached source-line trees, and cached inline trees.

## Risks

Ownership is mixed: `SRCLINE_UNKNOWN` is static, normal source-line strings are heap allocated, and inline symbols may be owned only when marked `inlined`. Duplicate address insertion always walks right and does not replace existing cached entries. Backend availability changes behavior at build time. Fallback strings depend on `show_sym`, `show_addr`, and symbol availability, so callers must free only through `zfree_srcline()`.

## Test and Build Signals

Signals include perf builds with each addr2line backend combination, config parsing for `addr2line.style`, successful lookup in DSOs with debug info, graceful fallback for kernel/perf pid maps and missing debug info, inline callchain display, cache insertion/find/delete, and leak-free deletion of fake inline symbols.
