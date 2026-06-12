# Research: sources/linux/tools/perf/util/srcline.h

## Purpose

`srcline.h` declares perf's address-to-source-line and inline-frame interfaces. It gives report, annotation, and histogram code a shared contract for resolving, caching, and freeing source-location strings.

## Important APIs and Data Structures

The header exposes `srcline_full_filename`, `srcline__unknown`, `SRCLINE_UNKNOWN`, and `MAX_INLINE_NEST`. It declares `struct inline_list`, which pairs a symbol with a source-line string, and `struct inline_node`, which stores an address and list of inline frames in an rbtree node. Public APIs cover source-line lookup, split file/line lookup, source-line tree cache management, inline parsing, inline tree cache management, inline list append helpers, inline symbol creation, and addr2line configuration.

## Control Flow

Callers resolve an address with `get_srcline()` or `__get_srcline()`, optionally enabling inline unwinding. DSOs can cache strings or inline nodes by address with the tree helpers. When finished, callers delete whole trees or individual inline nodes, which releases heap-owned source-line strings and fake inline symbols.

## Dependencies

The header depends on Linux list, rbtree, and type definitions, and forward-declares `struct dso` and `struct symbol`.

## Integration Points

`sort.c` uses this API for source-line sort and display columns. Annotation, callchain, addr2line backends, DSO cache code, and symbol management all meet at this interface.

## Risks

`SRCLINE_UNKNOWN` is a sentinel that must not be freed as a normal allocation. Inline list ordering depends on global callchain configuration. Tree insertion takes ownership of the object passed by the caller, so ownership mistakes can produce leaks or double frees.

## Test and Build Signals

Signals include successful inclusion by users that only have forward declarations, correct source-line fallback behavior, cache lifecycle tests, inline-frame ordering tests, and builds with optional addr2line backends enabled or disabled.
