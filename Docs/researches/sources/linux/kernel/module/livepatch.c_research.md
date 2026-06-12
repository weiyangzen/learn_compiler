# Research: sources/linux/kernel/module/livepatch.c

## Purpose
This file preserves enough ELF metadata for livepatch modules after normal module loading would otherwise discard temporary ELF data and init symbol tables.

## Important APIs/Data Structures
The internal APIs are `copy_module_elf()` and `free_module_elf()`. They operate on `mod->klp_info`, which stores an ELF header copy, section header table copy, section name string table copy, and symbol table index. It also adjusts the copied symbol section address to point at `mod->core_kallsyms.symtab`.

## Control Flow
When `main.c` has identified a livepatch module and completed the main load setup, it calls `copy_module_elf()`. The function allocates `klp_info`, duplicates the ELF header, section headers, and section strings, records the symtab index, and redirects the symtab section address to permanent core kallsyms storage. `free_module_elf()` frees these allocations during module teardown.

## Dependencies
The file depends on livepatch-enabled module fields, slab allocation, ELF metadata in `load_info`, and kallsyms behavior that preserves complete symbol tables for livepatch modules.

## Integration Points
`check_modinfo_livepatch()` in `main.c` marks modules as livepatch-capable. `load_module()` invokes `copy_module_elf()` before discarding temporary module input, and `free_module()` invokes `free_module_elf()` for livepatch modules.

## Risks
Any missing allocation cleanup would leak per-module livepatch metadata. The symtab address rewrite assumes `core_kallsyms.symtab` contains the complete original symbol table for livepatch modules; that contract is maintained in `kallsyms.c`.

## Test/Build Signals
Build inclusion requires `CONFIG_LIVEPATCH`. Runtime signals include successful loading of modules marked with `livepatch` modinfo and availability of preserved ELF metadata to livepatch infrastructure after init memory has been freed.
