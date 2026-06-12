# Research: sources/linux/scripts/kconfig/expr.c

## Purpose
`expr.c` implements the expression engine for Kconfig dependencies, visibility, selects, implies, ranges, and comparisons. It interns expression nodes, simplifies boolean/tristate logic, evaluates expressions to tristate values, invalidates cached expression results, and prints expressions for diagnostics/help text.

## Important APIs/Data Structures
- Public allocation helpers: `expr_alloc_symbol()`, `expr_alloc_one()`, `expr_alloc_two()`, `expr_alloc_comp()`, `expr_alloc_and()`, and `expr_alloc_or()`.
- Public transform/evaluation helpers: `expr_eliminate_eq()`, `expr_eq()`, `expr_eliminate_dups()`, `expr_transform()`, `expr_contains_symbol()`, `expr_depends_symbol()`, `expr_trans_compare()`, `expr_calc_value()`, and `expr_invalidate_all()`.
- Public printers: `expr_print()`, `expr_fprint()`, `expr_gstr_print()`, and `expr_gstr_print_revdep()`.
- `expr_hashtable` interns `struct expr` nodes by type and operands, and each node caches `val` plus `val_is_valid`.
- `trans_count` is a local fixed-point simplification counter.

## Control Flow
Allocation flows through `expr_lookup()`, which hashes expression type plus operand pointers and reuses an existing node when possible. Simplification happens in layers: equality elimination removes common operands, `expr_eliminate_yn()` removes obvious yes/no operands, `expr_join_or()` and `expr_join_and()` collapse compatible comparisons, and `expr_eliminate_dups()` repeats until no transforms occur. `expr_transform()` recursively rewrites negations and boolean comparisons into canonical forms.

Evaluation enters `expr_calc_value()`, returning `yes` for a null expression and otherwise using the cached value or calling `__expr_calc_value()`. Logical nodes combine tristates with `EXPR_AND`, `EXPR_OR`, and `EXPR_NOT`; comparison nodes calculate both symbols, parse numeric-compatible strings where possible, compare, and return `yes` or `no`.

## Dependencies
The implementation depends on `internal.h` for the expression hash table declaration, `lkc.h` for symbol data and string helpers, `hash.h`, `xalloc.h`, and standard C parsing/string routines. It calls into symbol evaluation (`sym_calc_value()`, `sym_get_string_value()`) and writes through `xfwrite()`/`struct gstr` helpers.

## Integration Points
`menu.c` uses expression transforms to propagate dependencies and finalize menu visibility. Symbol code uses expression evaluation for defaults, reverse dependencies, and range logic. Front ends consume printed expressions through menu help and search output. `confdata.c` invalidates expressions when user defaults are reread.

## Risks
Expression nodes are interned and treated as immutable enough for hash reuse, so any direct mutation would corrupt sharing. Cached values must be invalidated when symbol values change. Tristate simplifications are subtle, especially around `m`, `MODULES`, and boolean symbols tested against `m`. Numeric comparison parsing mixes signed, unsigned, and string fallback semantics, which can produce unexpected ordering if symbol types are wrong.

## Test/Build Signals
Strong signals include dependency-heavy Kconfig parsing, menu visibility tests with `depends on`, `select`, `imply`, and choices, plus expression print output in search/help views. Edge cases should cover boolean comparisons to `n/m/y`, nested negations, duplicate operands, integer and hex comparisons, string comparisons, and invalidation after config reload.
