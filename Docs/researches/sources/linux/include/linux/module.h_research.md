# Research: sources/linux/include/linux/module.h

## Purpose
`module.h` defines the public in-kernel module metadata, lifecycle, symbol lookup, reference, memory layout, kallsyms, notifier, and init/exit interfaces.

## Important APIs/Data Structures
Important structures include `modversion_info`, `module_kobject`, `module_attribute`, `module_version_attribute`, `enum module_state`, `enum mod_mem_type`, `struct module_memory`, `struct mod_kallsyms`, optional livepatch `klp_modinfo`, and the large `struct module`. Key macros include `module_init()`, `module_exit()`, `MODULE_ALIAS()`, `MODULE_LICENSE()`, `MODULE_AUTHOR()`, `MODULE_DESCRIPTION()`, `MODULE_DEVICE_TABLE()`, `MODULE_VERSION()`, `MODULE_FIRMWARE()`, `MODULE_IMPORT_NS()`, and memory-type iteration helpers. APIs include symbol get/put, module address lookup, refcounting, notifier registration, kallsyms lookup, bug-table hooks, signature policy helpers, and module cleanup helpers.

## Control Flow
Built-in code maps `module_init()`/`module_exit()` to initcall/exitcall sections, while loadable modules alias entry points to `init_module` and `cleanup_module`. The loader populates `struct module`, transitions states from unformed to coming/live/going, resolves symbols, exposes sysfs metadata/parameters, and releases init memory after initialization. Runtime users take module references before calling module-owned code and release them afterward.

## Dependencies
It depends on list/kobject/sysfs infrastructure, init sections, ELF types, module parameters, jump labels, export metadata, error injection, tracepoints, SRCU, static calls, dynamic debug, percpu support, and architecture-specific module data.

## Integration Points
Used by nearly every loadable driver or subsystem module, the module loader, kallsyms, livepatch, tracing, BPF events, ftrace, kprobes, sysfs, modinfo tooling, and symbol export/import validation.

## Risks
Reference mistakes can permit unload while code is executing or leak modules permanently. Metadata macros affect userspace tooling and GPL-only symbol checks. `struct module` is highly config-dependent, so direct field assumptions can break across builds.

## Test/Build Signals
Build signals include modules-enabled and built-in configurations, modpost, module signature/KALLSYMS/livepatch/tracing variants. Runtime signals include insmod/rmmod, sysfs module attributes, reference-count behavior, kallsyms address resolution, taint/license handling, and module unload stress.
