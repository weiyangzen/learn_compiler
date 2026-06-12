# Research: sources/linux/scripts/gdb/linux/modules.py

## Purpose
`modules.py` adds GDB helpers for inspecting loaded kernel modules and locating modules by name or text address.

## Important APIs/Data Structures
The file caches `struct module` and provides `has_modules()`, `module_list()`, and `find_module_by_name()`. It registers `$lx_module("name")`, `lx-lsmod`, and `lx-getmod-by-textaddr`. `lx-lsmod` reads module memory ranges, names, reference counters, and source users.

## Control Flow
`module_list()` evaluates the global `modules` list and iterates it with `lists.list_for_each_entry()`. `LxModule.invoke()` searches by module name and returns the matching dereferenced module. `LxLsmod.invoke()` prints a table and sums module memory sizes across configured module memory classes. `LxFindTextAddrinMod.invoke()` parses one hex address and checks whether it lies in each module's text memory interval.

## Dependencies
The module imports `linux.cpus`, `linux.utils`, `linux.lists`, and `linux.constants`. It depends on current kernel `struct module` fields including `mem`, `name`, `refcnt`, `source_list`, and module memory indexes such as `LX_MOD_TEXT`.

## Integration Points
`symbols.py` uses `modules.module_list()` and `modules.has_modules()` to load module debug symbols. Manual debugging uses the registered GDB commands/functions.

## Risks
The script assumes the module list symbol exists and that module memory layout matches the constants generated for this kernel. It silently returns no modules if the `modules` symbol cannot be evaluated, which can hide configuration or debug-info problems.

## Test/Build Signals
Interactive checks should run `lx-lsmod`, `$lx_module()`, and `lx-getmod-by-textaddr` on a target with loaded modules and compare with `/proc/modules` or known module load addresses.
