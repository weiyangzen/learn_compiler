# Research: sources/linux/scripts/kconfig/symbol.c

## Purpose
`symbol.c` implements Kconfig symbol lookup, value calculation, range validation, choice resolution, search, and recursive dependency checking.

## Important APIs/Data Structures
It defines constant symbols `symbol_yes`, `symbol_mod`, `symbol_no`, global `modules_sym`, `modules_val`, symbol hash table, and dependency check stack. Important APIs include `sym_get_type()`, `sym_calc_value()`, `sym_clear_all_valid()`, `sym_set_tristate_value()`, `choice_set_value()`, `sym_toggle_tristate_value()`, `sym_set_string_value()`, `sym_get_string_value()`, `sym_lookup()`, `sym_find()`, `sym_re_search()`, `sym_check_deps()`, `prop_get_symbol()`, and `prop_get_type_name()`.

## Control Flow
`sym_calc_value()` computes visibility, direct/reverse/implied dependencies, defaults, user values, transitional defaults, range validation, changed flags, and write eligibility. Choices are resolved by `sym_calc_choice()` through visible user selections, defaults, first visible unspecificed symbol, and reverse priority fallback. Dependency checks recursively walk expressions and properties with `SYMBOL_CHECK` state to detect cycles and print a diagnostic chain.

## Dependencies
It depends on Kconfig `struct symbol`, `struct menu`, `struct property`, expressions, hash/list helpers, regex search, and allocation helpers.

## Integration Points
Parser finalization calls dependency checks. All frontends call symbol getters/setters to present and modify configuration. Config writers rely on `SYMBOL_WRITE` and current values.

## Risks
Choice priority and transitional-symbol migration are subtle and regression-prone. Incorrect invalidation can leave stale values. Reverse dependencies can force values above direct dependencies and emit warnings that become fatal under `KCONFIG_WERROR`.

## Test/Build Signals
This group directly exercises choices, random choice dependency recalculation, unmet dependencies, recursive dependency errors, transitional migration, and string/range validation through `conf` tests.
