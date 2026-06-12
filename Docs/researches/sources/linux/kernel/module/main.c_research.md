# Research: sources/linux/kernel/module/main.c

## Purpose
This is the central Linux module loader and unloader implementation. It validates incoming module ELF images, handles signatures and version metadata, allocates final module memory, resolves symbols, applies relocations, exposes module state, runs module init/exit, and maintains the global module list.

## Important APIs/Data Structures
Major exported APIs include notifier registration, `find_symbol()`, `find_module()`, reference helpers, `__symbol_get()`, `__symbol_put()`, `init_module`, `finit_module`, `delete_module`, address lookup helpers, and `print_modules()`. Core data structures are the global `modules` list, `module_mutex`, `module_wq`, `mod_tree`, `struct load_info`, `struct module`, `struct module_use`, and the idempotent file-load table.

## Control Flow
`init_module()` copies a userspace buffer, while `finit_module()` reads from a file and may decompress. Both call `load_module()`. Loading proceeds through signature check, ELF cache/validation, early blacklist/version/duplicate checks, section layout and allocation, insertion as unformed, taint updates, percpu allocation, section discovery, modinfo setup, symbol simplification, relocation, post-relocation finalization, parameter parsing, sysfs setup, optional livepatch/codetag handling, and finally `do_init_module()`. Successful init marks the module live, emits notifications/uevents, drops the loader reference, and schedules init-memory freeing. Failure paths unwind in reverse. `delete_module()` validates permissions/dependencies, marks the module going, runs exit, notifies subsystems, and frees memory.

## Dependencies
The file depends on ELF, execmem, security hooks, module signatures, module params, kallsyms, ftrace, livepatch, BTF, jump labels, debugfs, proc/sysctl, RCU, percpu allocation, audit, codetag, strict RWX helpers, and architecture relocation/finalization hooks.

## Integration Points
It orchestrates all other files in this group through `internal.h`: decompression, signing, sysfs, kallsyms, versioning, tree lookup, kmemleak, stats, tracking, and livepatch. It also exposes syscall entry points and exported module APIs used by the rest of the kernel.

## Risks
The loader has many staged ownership transitions: temporary ELF copy, final module memory, RCU-visible list state, sysfs objects, references, and init memory. Any mismatch in unwind ordering risks leaks, stale RCU readers, executable writable mappings, duplicate module races, or unresolved dependencies. ELF validation must remain strict because later code trusts cached offsets and section names.

## Test/Build Signals
Build signals are broad config-matrix success and architecture relocation linkage. Runtime signals include successful `init_module`/`finit_module`, `/proc/modules` entries, sysfs module directories, tracepoints, notifier events, and clean unload. Failure counters in `stats.c` and kernel logs identify validation, duplicate, relocation, signature, and init failures.
