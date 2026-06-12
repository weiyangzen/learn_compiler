# Research: sources/linux/kernel/module/procfs.c

## Purpose
This file implements `/proc/modules`, the procfs listing of loaded modules and their state, size, reference information, dependencies, address, and taint flags.

## Important APIs/Data Structures
Important functions are `proc_modules_init()`, `modules_open()`, seq operations `m_start()`, `m_next()`, `m_stop()`, and `m_show()`, plus helpers `print_unload_info()` and `module_total_size()`. It reads `struct module`, `struct module_use`, `module_refcount()`, `module_flags()`, and module memory buckets.

## Control Flow
At module subsystem init, `proc_create("modules", ...)` registers the proc entry. Opening the file initializes seq iteration and records whether kernel pointers may be shown. Iteration holds `module_mutex`, skips unformed modules, computes total module memory size, prints unload/dependency fields, state, text base address or hidden pointer, and taint flags.

## Dependencies
The file depends on procfs, seq_file, kallsyms pointer visibility policy, `module_mutex`, and optional `CONFIG_MODULE_UNLOAD` dependency/refcount tracking.

## Integration Points
It exposes the global `modules` list maintained by `main.c` to userspace. It shares formatting behavior with `module_flags()` and pointer-visibility policy with kallsyms.

## Risks
The output format is a long-standing userspace ABI, so field order and placeholders are sensitive. Pointer hiding must follow `kallsyms_show_value()` to avoid leaking addresses. The listing holds `module_mutex`, so show logic should stay bounded.

## Test/Build Signals
Build inclusion requires `CONFIG_PROC_FS`. Runtime signal is a readable `/proc/modules` file showing live modules, their sizes, dependencies or `-`, state, text address policy, and taint markers.
