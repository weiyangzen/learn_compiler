# Research: sources/linux/scripts/kconfig/parser.y

## Purpose
`parser.y` is the Bison grammar for Kconfig. It parses Kconfig statements into the shared menu, symbol, property, dependency, and choice model used by all Kconfig frontends.

## Important APIs/Data Structures
Global parser state includes `current_menu`, `current_entry`, and `current_choice`. Grammar actions call `menu_add_entry()`, `menu_add_prompt()`, `menu_add_expr()`, `menu_add_symbol()`, `menu_add_dep()`, `menu_add_visibility()`, `menu_set_type()`, `menu_finalize()`, `sym_lookup()`, `expr_alloc_*()`, `zconf_nextfile()`, and preprocessor `variable_add()`. Post-parse validators include `transitional_check_sanity()` and `choice_check_sanity()`.

## Control Flow
The grammar accepts optional `mainmenu` followed by statements for assignments, configs, menuconfigs, choices, menus, if blocks, comments, and sourced files. `conf_parse()` initializes scanning and root menu state, invokes `yyparse()`, writes dependency metadata, frees preprocessor variables, finalizes menus, checks recursive dependencies, validates transitional symbols and choice members, and marks configuration changed.

## Dependencies
It depends on lexer-provided tokens, current filename/line state, `lkc.h`, `internal.h`, expression helpers, menu helpers, symbol helpers, and `preprocess.h`.

## Integration Points
All UI and command frontends begin by calling `conf_parse()`. `source` statements integrate with file include tracking and lexer stack handling. Assignment statements feed the Kconfig preprocessor.

## Risks
Semantic checks are split between grammar actions and post-parse passes, so changes to symbol/property rules can require updates in both places. Transitional symbols are intentionally restricted to type plus help; relaxing that would affect migration semantics. Include/end-token location checks are important for precise diagnostics.

## Test/Build Signals
Bison generation and Kconfig parser compilation are primary build signals. Tests in this group cover choices, conditional dependencies, recursive dependencies/includes, repeated includes, preprocessing, and transitional-symbol validation.
