# Research: sources/linux/include/linux/dynamic_debug.h

## Purpose
This header implements the compile-time macro layer and data structures for Linux dynamic debug callsites and debug classes.

## Important APIs/data structures
- `struct _ddebug` is emitted into the `__dyndbg` ELF section for each dynamic debug callsite, storing module, function, file, format, line, class ID, flags, and optional jump-label static key.
- Flag macros control printing and optional inclusion of module, function, line, thread ID, source name, and stack dump.
- `enum class_map_type`, `struct ddebug_class_map`, `DECLARE_DYNDBG_CLASSMAP()`, `struct _ddebug_info`, and `struct ddebug_class_param` support class-based debug control.
- Dynamic debug macros include `dynamic_pr_debug()`, `dynamic_dev_dbg()`, `dynamic_netdev_dbg()`, `dynamic_ibdev_dbg()`, `dynamic_hex_dump()`, and class variants.
- Module parameter helpers include `ddebug_dyndbg_module_param_cb()`, `param_set_dyndbg_classes()`, `param_get_dyndbg_classes()`, and `param_ops_dyndbg_classes`.

## Control flow
When dynamic debug is enabled, each macro instantiation creates a static `_ddebug` descriptor, tests the descriptor through a flag or jump-label branch, then calls the matching debug print function and optionally dumps the stack. When dynamic debug is disabled, macros compile to `no_printk()`, `dev_no_printk()`, or dead code, preserving format checking without runtime output.

## Dependencies
The header depends on build bug checks, optional jump labels, printk/device/netdevice/IB debug functions, module sections, string/errno/printk stubs, and `CONFIG_DYNAMIC_DEBUG`, `CONFIG_DYNAMIC_DEBUG_CORE`, `DYNAMIC_DEBUG_MODULE`, and `CONFIG_JUMP_LABEL`.

## Integration points
It integrates `pr_debug()`-style callsites and subsystem debug classes with debugfs dynamic debug control and module parameters. Class maps enable subsystem-specific controls such as level or named-class bitmaps.

## Risks
Callsite descriptors live in special ELF sections, so macro changes affect linker/runtime discovery. Class IDs are limited to 6 bits and enforced with `BUILD_BUG_ON_MSG`. Dynamic debug branch/static-key behavior depends on configuration and `DEBUG`. Disabled builds intentionally ignore `dyndbg` parameters except for a warning path.

## Test/build signals
Build signals include successful macro expansion, section generation, and format checking in enabled/disabled configs. Runtime signals include callsites appearing in dynamic debug control, class parameters toggling expected callsites, and jump-label toggles enabling output without excessive overhead.
