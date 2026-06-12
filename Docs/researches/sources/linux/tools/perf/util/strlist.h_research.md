# Research: sources/linux/tools/perf/util/strlist.h

## Purpose

`strlist.h` declares a sorted string-list abstraction used by perf filters and option handling.

## Important APIs and Data Structures

`struct str_node` embeds an rbtree node and owns a string pointer. `struct strlist` embeds `struct rblist` and stores a `file_only` policy flag. `struct strlist_config` controls file-only behavior and optional directory substitution. Public APIs create, delete, add, load, remove, find, and index entries. Inline helpers test membership, emptiness, entry count, and support first/next iteration. Macros provide normal and safe iteration.

## Control Flow

Callers create a list from an optional comma-separated string and configuration, then add or load more entries as needed. Lookups use rblist search, indexed access uses rblist entry traversal, and iteration walks the cached rbtree in sorted order.

## Dependencies

The header depends on Linux rbtree definitions, `<stdbool.h>`, and perf `rblist.h`.

## Integration Points

`sort.c` uses strlists for singleton filter elision and symbol/DSO/comm filter metadata. Other perf option parsers can reuse the list for sorted membership checks and file-backed lists.

## Risks

The safe-iteration macro evaluates `strlist__next(pos)` even when the list is empty because `pos` is initialized from `strlist__first()`, but `strlist__next()` handles NULL. The abstraction exposes `struct str_node` internals, so external code can misuse the embedded rbtree node or string pointer. Iteration order is lexical, not input order.

## Test and Build Signals

Signals include direct include compilation, iteration macros on empty and populated lists, membership tests, indexed access, file-only configuration behavior, and cleanup through `strlist__delete()`.
