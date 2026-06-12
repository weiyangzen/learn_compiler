# Research: sources/linux/kernel/module/kallsyms.c

## Purpose
This file implements kallsyms support for modules: laying out module symbol tables, building temporary and core symbol views, resolving module addresses to symbol names, and iterating symbols for debugging and tracing consumers.

## Important APIs/Data Structures
Important APIs include `layout_symtab()`, `add_kallsyms()`, `init_build_id()`, `module_address_lookup()`, `lookup_module_symbol_name()`, `module_get_kallsym()`, `module_kallsyms_lookup_name()`, `find_kallsyms_symbol_value()`, and `module_kallsyms_on_each_symbol()`. It uses `struct mod_kallsyms`, ELF symbol tables, typetabs, module `core_kallsyms`, and `struct load_info` offsets.

## Control Flow
During layout, `layout_symtab()` appends full symbol/string tables to init data and a reduced core symbol table to permanent data. After relocation, `add_kallsyms()` fills the full init view and core-only view, computes symbol types, and publishes `mod->kallsyms` via RCU. After module init completes, `main.c` switches `mod->kallsyms` to the core view. Lookup paths traverse modules under RCU, find the containing module, and scan symbols for the closest preceding address or exact name.

## Dependencies
The file depends on kallsyms, module symbol definitions, build-id parsing, bsearch, RCU module list access, and section layout metadata encoded by `module_get_offset_and_type()`. `CONFIG_KALLSYMS_ALL` changes which symbols are retained in the core view.

## Integration Points
`main.c` calls `layout_symtab()`, `add_kallsyms()`, and `init_build_id()` during module loading. `/proc/modules`, sysfs section visibility, stack traces, tracing, kprobes, and debugging paths depend on these symbol lookup services.

## Risks
Symbol table lifetime is delicate because init memory is freed after module init while RCU readers may still walk symbol data. Reduced core symbol filtering must not drop symbols required by livepatch modules. Address lookup deliberately avoids heavy locking in failure paths, so RCU publication and teardown order are critical.

## Test/Build Signals
Build inclusion requires `CONFIG_KALLSYMS`. Runtime signals include successful module symbol names in stack traces, `/proc/kallsyms`, and `module_address_lookup()`. Livepatch modules should retain complete symbols in core kallsyms.
