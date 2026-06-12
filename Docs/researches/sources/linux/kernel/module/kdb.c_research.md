# Research: sources/linux/kernel/module/kdb.c

## Purpose
This file implements KDB’s module listing command. It provides an in-kernel debugger view similar to `lsmod`, with module memory breakdowns and state.

## Important APIs/Data Structures
The only function is `kdb_lsmod(int argc, const char **argv)`. It iterates the global `modules` list and reads `struct module` fields including name, state, memory buckets (`MOD_TEXT`, `MOD_RODATA`, `MOD_RO_AFTER_INIT`, `MOD_DATA`), module pointer, text base, and unload reference information.

## Control Flow
The command rejects any arguments with `KDB_ARGCOUNT`. It prints a header, walks all modules, skips `MODULE_STATE_UNFORMED`, emits size and address columns, prints the state label, and optionally prints module reference count and usage list when unloading support is enabled.

## Dependencies
The file depends on KDB printing APIs, module internals, and optionally `CONFIG_MODULE_UNLOAD` for reference count and usage data. It assumes debugger context access to the module list.

## Integration Points
It is compiled under `CONFIG_KGDB_KDB` and exposes module information to KDB users. It consumes the same global module list maintained by `main.c` and the same `module_use` graph created for unload dependency tracking.

## Risks
The function walks the module list without explicitly taking `module_mutex` in this file, relying on debugger context constraints. Output for usage links appears to iterate `source_list` but prints `use->target->name`, so consumers should treat it as debugger-oriented diagnostics rather than a stable ABI.

## Test/Build Signals
Build inclusion requires `CONFIG_KGDB_KDB`. Runtime signal is the KDB `lsmod` command showing live, loading, and unloading modules with memory segment sizes and base addresses.
