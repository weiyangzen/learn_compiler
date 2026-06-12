# Research: sources/linux/kernel/module/internal.h

## Purpose
This header defines the private interface shared by the module loader implementation files. It centralizes loader state structures, optional feature stubs, symbol lookup contracts, versioning helpers, decompression hooks, sysfs hooks, strict RWX hooks, and module tree lookup hooks.

## Important APIs/Data Structures
Core data structures include `struct kernel_symbol`, `struct load_info`, `struct find_symbol_arg`, `struct module_use`, `enum fail_dup_mod_reason`, `struct mod_fail_load`, `struct mod_unload_taint`, `struct mod_tree_root`, and `struct modversion_info_ext`. Important declarations include `find_symbol()`, `find_module_all()`, `module_get_offset_and_type()`, `module_flags()`, `module_next_tag_pair()`, `module_decompress()`, `mod_tree_insert()`, `module_sig_check()`, `layout_symtab()`, `add_kallsyms()`, `mod_sysfs_setup()`, and `check_version()`.

## Control Flow
The header does not run control flow directly, but it shapes loader flow through contracts and config-dependent inline stubs. `load_info` is populated during copy, validation, decompression, section indexing, relocation, and final allocation. Optional features can be compiled out while keeping the main loader code calling stable helper names.

## Dependencies
It depends on ELF definitions, module definitions, mutexes, RCU list support, memory-management types, and many config symbols: livepatch, module stats, duplicate autoload debugging, unload taint tracking, decompression, tree lookup, signature checking, kmemleak, kallsyms, sysfs, and modversions.

## Integration Points
Every C file in `kernel/module/` that needs private loader state includes this header. It bridges `main.c` with smaller optional components such as `decompress.c`, `signing.c`, `sysfs.c`, `version.c`, `tree_lookup.c`, `stats.c`, and `tracking.c`.

## Risks
Because it encodes cross-file invariants, incorrect stubs or mismatched declarations can hide missing feature behavior until runtime. `load_info` field ownership is staged and subtle; using fields before their validation phase can produce invalid pointer access. Section offset encoding in `sh_entsize` must stay consistent with `main.c` and `kallsyms.c`.

## Test/Build Signals
The header’s main signal is successful compilation across many config permutations. Runtime signals come from optional feature paths exercising the same main loader calls with real implementations or stubs.
