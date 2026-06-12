# Research: sources/linux/scripts/kconfig/internal.h

## Purpose
`internal.h` exposes private Kconfig-core globals shared between implementation files but not intended as front-end API. It declares hash tables for symbols and expressions, parser/menu construction cursors, and current source-location state.

## Important APIs/Data Structures
- `SYMBOL_HASHSIZE` and `EXPR_HASHSIZE` define hash table sizes.
- `sym_hashtable` and `expr_hashtable` are declared through `HASHTABLE_DECLARE`.
- `for_all_symbols(sym)` wraps hash iteration over all symbols.
- `expr_invalidate_all()` is declared for cache invalidation.
- `current_menu`, `current_entry`, `cur_filename`, and `cur_lineno` expose parser/menu construction state.

## Control Flow
The header itself has no runtime flow. Parser and menu-building code update the current menu/entry and source location while constructing the tree. Consumers iterate all symbols through the macro or invalidate all expression values when config inputs change.

## Dependencies
It depends on `hashtable.h` and forward-declares `struct menu`. The actual globals are defined in implementation files such as symbol, expression, lexer, and menu modules.

## Integration Points
`confdata.c` uses `for_all_symbols()` and `expr_invalidate_all()`. `expr.c` defines `expr_hashtable`. Menu/parser code use current menu state and source-location globals when attaching properties and diagnostics.

## Risks
This header bypasses encapsulation by design. Changes to hash sizing or global names affect many core files. The source-location globals must track parser state accurately or warnings and property locations become misleading.

## Test/Build Signals
Any Kconfig host-tool build catches declaration/definition mismatches. Behavioral signals include correct warning locations, successful full-symbol iteration during config reads/writes, and expression cache invalidation after reloading `.config`.
