# Research: sources/linux/kernel/module/tracking.c

## Purpose
This file records modules that tainted the kernel and were later unloaded. It preserves diagnostic context after a tainted module is no longer present in the live module list.

## Important APIs/Data Structures
Internal APIs are `try_add_tainted_module()` and `print_unloaded_tainted_modules()`. The main data structure is `struct mod_unload_taint`, stored on `unloaded_tainted_modules`, with module name, taint bitmask, and unload count. Debugfs seq operations expose the list through `unloaded_tainted`.

## Control Flow
During module teardown, the loader calls `try_add_tainted_module()` under module-list protection. If the module has no taints, it returns. If a matching name and overlapping taint record exists, it increments the count; otherwise it allocates and links a new record. `print_unloaded_tainted_modules()` appends records to module diagnostic output. With debugfs, module init creates `modules/unloaded_tainted` and seq operations read the RCU list.

## Dependencies
The file depends on debugfs, seq_file, RCU lists, `module_mutex` discipline, module taint formatting via `module_flags_taint()`, and `mod_debugfs_root`.

## Integration Points
`free_module()` in `main.c` calls `try_add_tainted_module()` after RCU synchronization and before unlocking `module_mutex`. `print_modules()` calls `print_unloaded_tainted_modules()` for crash/log diagnostics.

## Risks
Records are retained indefinitely, so repeated distinct tainted module names consume memory. Matching uses overlapping taint bits rather than exact equality, which merges some histories. Debugfs creation assumes the module debugfs root exists when this module init runs.

## Test/Build Signals
Build inclusion requires `CONFIG_MODULE_UNLOAD_TAINT_TRACKING`. Runtime signals include unloaded tainted modules in `print_modules()` output and a debugfs `unloaded_tainted` file when debugfs is enabled.
