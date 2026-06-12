# Research: sources/linux/tools/perf/util/dwarf-aux.c

## Purpose

`dwarf-aux.c` implements perf's helper layer over elfutils libdw. It turns raw DWARF compile-unit and DIE APIs into operations perf probe, annotation, and data-type analysis can use: source-path lookup, line lookup, function and inline-scope search, type/member resolution, variable location matching, optimization detection, prologue skipping, and CFA decoding.

## Important APIs and Data Structures

- CU helpers: `cu_find_realpath()`, `cu_get_comp_dir()`, `cu_find_lineinfo()`, and `cu_walk_functions_at()`.
- Function and inline DIE helpers: `die_entrypc()`, `die_is_func_def()`, `die_is_func_instance()`, `die_find_realfunc()`, `die_find_tailfunc()`, `die_find_top_inlinefunc()`, `die_find_inlinefunc()`, `die_walk_instances()`, and `die_walk_lines()`.
- Type and member helpers: `die_get_type()`, `__die_get_real_type()`, `die_get_real_type()`, `die_get_pointer_type()`, `die_is_signed_type()`, `die_get_data_member_location()`, `die_find_member()`, `die_get_member_type()`, and `die_deref_ptr_type()`.
- Variable helpers: `die_find_variable_at()`, `die_get_typename*()`, `die_get_varname()`, `die_get_var_range()`, `die_find_variable_by_reg()`, `die_find_variable_by_addr()`, `die_collect_vars()`, and `die_collect_global_vars()`.
- Internal callback state includes address-search records, line-walk records, variable search records, and `struct die_var_type` nodes carrying DIE offsets, address ranges, registers, offsets, and whether a register represents an address.

## Control Flow

Source line lookup first prefers function declaration line information when the queried address is exactly a function entry, then falls back to a binary search through CU line records and selects statement lines. Function lookup uses `dwarf_getfuncs()` for subprograms, while inline lookup recursively searches child DIEs that have the target PC.

The generic `die_find_child()` walker lets callbacks choose end, child-only, sibling-only, or child-plus-sibling traversal. Higher-level searches reuse this walker for variables, members, inline functions, and scopes. Type resolution follows `DW_AT_type` references, optionally skipping qualifiers and typedefs. Variable-by-register matching reads location expressions/ranges, accepts only a small set of non-transforming DW_OPs, then compares requested register and offset against DIE type size and pointer semantics.

## Dependencies

This file depends on elfutils `dwarf.h`, `libdw`, and `libdwfl` types through `dwarf-aux.h`, plus perf utilities `debug.h`, `dwarf-regs.h`, `strbuf.h`, and `string2.h`. It assumes libdw line tables, range lists, CFI, DIE attributes, location expressions, and compile-unit file tables are available and internally consistent.

## Integration Points

The helpers are consumed by perf's probe finder, annotation/data-type tooling, and any code that needs to map sample addresses back to source, scopes, variables, and types. `dwarf-regs.h` integration is visible in frame-base and register-location handling through `DWARF_REG_FB`. `strbuf` output is used for user-visible probe variable/type formatting.

## Risks

DWARF producer differences are a major risk: missing `DW_AT_comp_dir`, clang DWARF5 file-index quirks, GCC declaration bugs, absent range lists, or unexpected location expressions can all produce false negatives. Several paths assume sorted line/location ranges or simple DW_OP patterns; complex expressions are deliberately rejected. The recursive optimization detector can traverse large DIE trees. `die_collect_vars()` and `die_collect_global_vars()` allocate linked nodes that callers must free.

## Test and Build Signals

Build requires elfutils/libdw support and successful inclusion of perf utility headers. Useful runtime signals include `perf probe` resolving function entries and inline call sites, data-type/variable lookup matching register and stack variables, correct prologue-skipping for unoptimized code, no leaks in collected variable lists, and graceful `-ENOENT`/`-EINVAL` behavior on stripped or incomplete debuginfo.
