# Research: sources/linux/include/linux/taskstats_kern.h

## Purpose
Declares kernel-side taskstats hooks used to allocate, free, initialize, and emit per-task statistics on exit.

## Important APIs/Data Structures
With `CONFIG_TASKSTATS`, it exposes `taskstats_cache`, `taskstats_exit_mutex`, `taskstats_tgid_free()`, `taskstats_exit()`, and `taskstats_init_early()`. `taskstats_tgid_free()` frees `signal_struct::stats` from the taskstats slab cache when present.

## Control Flow
Early initialization sets up taskstats resources. On task or thread-group exit, `taskstats_exit()` emits statistics. Signal-structure teardown calls `taskstats_tgid_free()` to release group stats.

## Dependencies
The header includes taskstats UAPI definitions, signal-aware scheduler declarations, and slab allocation APIs.

## Integration Points
Process exit, generic netlink taskstats reporting, signal lifetime management, and extended accounting all meet at these declarations.

## Risks
Disabled configurations compile the hooks to no-ops, so callers must not assume statistics exist. The exit mutex hints at serialization requirements around exit reporting and shared group stats.

## Test/Build Signals
Compile with and without `CONFIG_TASKSTATS`. Runtime validation should check early init, process and thread-group exit reports, slab free paths, and no-op behavior when taskstats is disabled.
