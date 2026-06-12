# Research: sources/linux/tools/perf/util/annotate-data.c

## Purpose
This file converts sampled memory-access instructions into DWARF data types for perf annotate. It resolves variables by address, register, stack location, or instruction-tracked type state, maintains per-DSO type and global-variable caches, records offset histograms for data types, and prints type-member profiles.

## Important APIs/data structures
The public entry points are `find_data_type()`, `annotated_data_type__update_samples()`, `annotated_data_type__tree_delete()`, `global_var_type__tree_delete()`, `hist_entry__annotate_data_tty()`, `annotated_data_type__get_member_name()`, and type-state helpers used by architecture files. Core structures are `annotated_data_type`, `annotated_member`, `type_state`, `type_state_reg`, `type_state_stack`, `data_loc_info`, and the internal `global_var_entry`. `type_match_result` tracks why a lookup succeeded or failed.

## Control flow
Lookup starts in `find_data_type()`, initializes the requested type offset, and calls `find_data_type_die()`. That function translates runtime IP to DWARF PC, finds the compile unit, handles PC-relative globals, collects nested scopes, detects frame-base/CFA rules, searches inner-to-outer scopes for matching variables, and falls back to instruction tracking. Instruction tracking builds shortest basic-block paths, collects variable locations per scope, updates a `type_state` before and after each instruction, and calls the architecture `update_insn_state` callback to model register/stack transfers. Once a `Dwarf_Die` is found, `dso__findnew_data_type()` interns it in the DSO RB tree and optionally expands struct/union members recursively.

## Dependencies
The file depends on libdw/debuginfo helpers for DIE search, ranges, locations, types, CFA, and variable collection. It also depends on perf map, DSO, symbol, thread, evsel/evlist, hists, sort, strbuf, and annotation APIs, especially `annotate_get_basic_blocks()`, `annotate_get_insn_location()`, and `annotate_calc_pcrel()`.

## Integration points
`hist_entry__get_data_type()` in `annotate.c` calls into this file through `find_data_type()`. Architecture files call back into its type-state helpers to propagate register and stack type information. Data-type histograms are updated during sample processing and later printed by `hist_entry__annotate_data_tty()` or used by TUI support. Global variable caches are stored on the DSO and shared across lookups.

## Risks
The code is only compiled for real functionality with `HAVE_LIBDW_SUPPORT`; otherwise header stubs return failure. Type resolution quality depends on DWARF completeness, correct map address translation, valid CFA/frame-base data, and architecture callbacks. Instruction tracking is currently limited to x86 and PowerPC. Global-variable cache population scans all CUs and can be expensive. Several heuristics are kernel/x86-specific, including per-cpu and canary handling. Histogram allocation scales with full type size, which can be large.

## Test/build signals
Build should be exercised with libdw enabled and disabled. Runtime signals include nonzero `ann_data_stat.insn_track`, useful data-type names in annotate output, member names for struct offsets, and sensible `no_*` counters for failures. Focused tests need local variables, globals, frame-base/CFA stack variables, inlined scopes, per-cpu variables, stack canaries, invalid offsets, missing debug info, and grouped events for histogram printing.
