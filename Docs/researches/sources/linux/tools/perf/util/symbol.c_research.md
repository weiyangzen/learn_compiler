# Research: sources/linux/tools/perf/util/symbol.c

## Purpose
Owns perf's generic symbol management: global symbol configuration, symbol allocation and rb-tree indexes, DSO symbol loading policy, kallsyms/module splitting, vmlinux/kcore discovery, filter-list setup, demangling, and lifecycle initialization.

## Important APIs/data structures
Defines global `struct symbol_conf symbol_conf`, `vmlinux_path__nr_entries`, and `vmlinux_path`. Exports symbol tree operations such as `symbol__new`, `symbol__delete`, `symbols__delete`, insertion/find/iteration/name sort helpers, duplicate/end fixups, `modules__parse`, `compare_proc_modules`, `dso__load`, `dso__load_vmlinux`, `dso__load_vmlinux_path`, `__dso__load_kallsyms`, `dso__load_kallsyms`, `symbol__init`, `symbol__exit`, `symbol__config_symfs`, `symbol__validate_sym_arguments`, and `dso__demangle_sym`.

Important local data structures include `map_list_node` for temporary kcore maps and `module_info` for module comparison/validation trees.

## Control flow
Symbol objects are allocated with optional private annotation storage before the `struct symbol`, inserted into cached rb-trees by start address, optionally sorted into name arrays, and fixed up for zero-length and duplicate symbols. `dso__load` locks the DSO, handles perf JIT maps, dispatches kernel DSOs to kernel/guest loading, otherwise iterates candidate binary types, chooses symbol/runtime sources, calls `dso__load_sym`, and optionally synthesizes PLT symbols.

Kernel loading first honors explicit kallsyms/vmlinux options, then build-id/vmlinux paths, then kallsyms discovery. Kallsyms loading parses all symbols, fixes ends/duplicates, tries kcore, and splits symbols across kernel/module maps. Initialization aligns private storage, initializes ELF support, builds vmlinux search paths, parses configured filters, normalizes symfs, and reads kernel pointer restrictions.

## Dependencies
Depends on perf annotation, build-id, capability, CPU map, DSO, event, machine, map, mem-info, namespaces, header, path, demanglers, kallsyms, strlist/intlist, Linux rb-tree/list/string/time helpers, and the ELF/minimal providers declared in `symbol.h`/`symsrc.h`.

## Integration points
This is the central integration point between perf samples/maps and human-readable symbol names. It feeds reporting, annotation, callchains, kernel map setup, build-id cache lookup, JIT perf-map loading, and guest kernel symbol handling. Architecture hooks can override symbol-name normalization/comparison, best-symbol choice, and ELF symbol updates.

## Risks
The file coordinates many mutable globals and DSO internals, so initialization order matters, especially `symbol__annotation_init` before `symbol__init`. Kernel/kcore paths depend on `/proc/kallsyms`, `/proc/modules`, build-id cache, permissions, and relocation reference symbols. Duplicate/end fixups may hide aliases unless `allow_aliases` is set. The shown source has suspicious duplicated code in `dso__find_symbol_by_name` arguments and one duplicated assignment in guest path, which should be verified in the actual build.

## Test/build signals
Coverage should include symbol tree insertion/find/name lookup, duplicate and zero-size fixups, perf JIT maps, user DSO loading, explicit vmlinux/kallsyms, build-id cache lookup, kcore and non-kcore kernel flows, guest kernel flows, symfs flat/hierarchy layouts, filter parsing, and demangling for Rust/C++/OCaml/Java names.
