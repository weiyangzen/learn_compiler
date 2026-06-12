# Research: sources/linux/drivers/remoteproc/remoteproc_debugfs.c

## Purpose
This file provides remoteproc debugfs visibility and debug controls. It creates per-remoteproc files for name, recovery mode, crash injection, resource table inspection, carveout inspection, coredump mode, and firmware trace buffers.

## Important APIs/Data Structures
Important externally used functions are `rproc_init_debugfs()`, `rproc_exit_debugfs()`, `rproc_create_debug_dir()`, `rproc_delete_debug_dir()`, `rproc_create_trace_file()`, and `rproc_remove_trace_file()`. It operates on `struct rproc`, `struct rproc_debug_trace`, firmware resource structs, and debugfs `file_operations`/seq-file helpers.

## Control Flow
Framework initialization creates a top-level debugfs directory named after `KBUILD_MODNAME`. `rproc_create_debug_dir()` creates a per-device directory and files. Read handlers render current state: trace reads translate trace device addresses to host virtual addresses, resource-table reads walk `rproc->table_ptr->offset[]`, and carveout reads walk `rproc->carveouts`. Write handlers change coredump configuration, enable/disable/trigger recovery, or inject a crash type through `rproc_report_crash()`. Trace files are added when the core handles trace resource entries and removed during resource cleanup.

## Dependencies
The implementation depends on debugfs, seq-file show attributes, user-copy helpers, `rproc_da_to_va()`, `rproc_trigger_recovery()`, `rproc_report_crash()`, and resource-table definitions from the remoteproc public headers.

## Integration Points
`remoteproc_core.c` calls the init/exit and per-device create/delete functions. Trace resource handling in `remoteproc_core.c` calls `rproc_create_trace_file()` and stores the returned dentry. Coredump and recovery controls mirror the sysfs controls in `remoteproc_sysfs.c`, giving both administrative and debugging paths to the same state.

## Risks
Debugfs is not a stable ABI and can expose powerful controls such as crash injection and recovery changes. The resource-table printer trusts `rproc->table_ptr` shape after core validation; stale or corrupted table pointers could produce misleading output. Trace reads call `strnlen()` over remote memory and depend on correct `rproc_da_to_va()` mappings. The write handlers compare user strings with `strncmp()` using the original count, so newline stripping and buffer bounds are important.

## Test/Build Signals
Runtime signals are the presence of `/sys/kernel/debug/remoteproc/remoteprocX/` style entries, readable `resource_table` and `carveout_memories`, trace files named `traceN`, and working writes to `recovery`, `coredump`, and `crash`. Build signals include successful debugfs conditional integration and references from `remoteproc_core.c`.
