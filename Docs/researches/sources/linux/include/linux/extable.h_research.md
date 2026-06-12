# Research: sources/linux/include/linux/extable.h

## Purpose
Declares exception table search, sort, and trim helpers used to recover from faulting instruction ranges in kernel, module, and BPF JIT code.

## Important APIs/Data Structures
Forward-declares `struct module` and `struct exception_table_entry`. APIs include `search_extable()`, `sort_extable()`, `sort_main_extable()`, `trim_init_extable()`, `search_exception_tables()`, `search_kernel_exception_table()`, and optional `search_module_extables()`/`search_bpf_extables()`.

## Control Flow
Fault handling searches the main kernel, module, and BPF exception tables for the faulting address. Build/init code sorts tables for binary search and trims init-only module entries after init memory is discarded.

## Dependencies
Includes `linux/stddef.h` and `linux/types.h`; behavior depends on `CONFIG_MODULES` and `CONFIG_BPF_JIT`.

## Integration Points
Integrates low-level exception/fault handlers, module loader, init memory cleanup, and BPF JIT exception recovery.

## Risks
Tables must be sorted and address ranges must match generated exception entries. Disabled module/BPF support returns `NULL`, so callers must handle absent tables.

## Test/Build Signals
Signals include fault-injection/usercopy exception tests, module load/unload with extables, BPF JIT fault recovery, and sorted-table validation.
