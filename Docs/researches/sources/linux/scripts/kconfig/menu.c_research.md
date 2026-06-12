# Research: sources/linux/scripts/kconfig/menu.c

## Purpose
`menu.c` constructs, finalizes, validates, traverses, and describes the Kconfig menu tree. It is the bridge between parser-produced entries/properties and front-end-visible menu structures with fully propagated dependencies and visibility.

## Important APIs/Data Structures
- Global `rootmenu` is the root `struct menu`; `last_entry_ptr` tracks insertion point during parsing.
- Construction APIs include `_menu_init()`, `menu_add_entry()`, `menu_add_menu()`, `menu_end_menu()`, `menu_add_dep()`, `menu_set_type()`, `menu_add_prompt()`, `menu_add_visibility()`, `menu_add_expr()`, and `menu_add_symbol()`.
- Finalization and traversal APIs include `menu_finalize()`, `menu_next()`, `menu_is_visible()`, `menu_is_empty()`, `menu_get_prompt()`, parent-menu helpers, `get_relations_str()`, `menu_get_ext_help()`, and `menu_dump()`.
- Validation helpers inspect defaults, ranges, selects, implies, choice defaults, and missing types.

## Control Flow
Parser actions call construction APIs while `current_menu` and `current_entry` identify the current insertion context. `menu_finalize()` recursively propagates parent dependencies into child menu nodes and properties, rewrites `m` through `MODULES`, simplifies expressions, accumulates direct/reverse/implied dependencies, creates automatic submenus for dependent consecutive entries, flattens promptless or `if` nodes, and validates symbols once.

Visibility flow uses `menu_is_visible()`, which evaluates prompt visibility and symbol values, allowing parent menu visibility when children are visible. Help/search flow builds `struct gstr` output with definitions, prompts, dependencies, locations, selects, implies, and reverse-dependency lists.

## Dependencies
It depends on `lkc.h`, `internal.h`, expression transforms/evaluation, symbol helpers, list helpers, and `xalloc.h`. Source-location diagnostics use `cur_filename` and `cur_lineno`.

## Integration Points
Parser code uses construction APIs. Front ends traverse `rootmenu` and call visibility, prompt, help, and parent-menu helpers. `expr.c` provides simplification/evaluation. Symbol logic consumes populated property lists and dependency expressions.

## Risks
Finalization mutates tree topology and dependency expressions, so callers must parse before traversing. Automatic submenu creation and promptless-node flattening are subtle and can change UI structure. Select/imply dependency accumulation must preserve source locations and conditions. Choice handling relies on special null-name symbols.

## Test/Build Signals
Signals include successful parsing of real Kconfig trees, correct menu hierarchy in menuconfig/gconfig, expected help/search relation output, warnings for invalid defaults/ranges/selects, and correct visibility under nested `menu`, `if`, `depends on`, `visible if`, choice, select, and imply constructs.
