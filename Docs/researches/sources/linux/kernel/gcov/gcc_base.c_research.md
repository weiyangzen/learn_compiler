# Research: sources/linux/kernel/gcov/gcc_base.c

## Purpose
Provides GCC-generated gcov runtime entry points that are common across GCC backend layout implementations. It registers profiling records with the kernel gcov subsystem and exports no-op merge/flush symbols expected by instrumented object files.

## Important APIs/data structures
Main exported API is `__gcov_init(struct gcov_info *info)`. Stub exports include `__gcov_flush()`, `__gcov_merge_add()`, `__gcov_merge_single()`, `__gcov_merge_delta()`, `__gcov_merge_ior()`, `__gcov_merge_time_profile()`, `__gcov_merge_icall_topn()`, and `__gcov_exit()`. It uses opaque `struct gcov_info` functions from `gcov.h`.

## Control flow
When GCC constructor code calls `__gcov_init()`, this file locks `gcov_lock`, records and logs the first observed version magic, links the info into the active backend list, optionally emits `GCOV_ADD`, and unlocks. Merge and flush functions are exported solely to satisfy generated code references and intentionally do nothing for in-kernel profiling.

## Dependencies
Depends on `gcov_lock`, `gcov_events_enabled`, `gcov_event()`, `gcov_info_version()`, and `gcov_info_link()` supplied by the selected GCC backend. It also depends on exported symbol visibility so instrumented modules can resolve the runtime hooks.

## Integration points
Bridges compiler-generated instrumentation and `fs.c` event handling. It is not a data-format implementation; it delegates list and record interpretation to files such as `gcc_4_7.c`.

## Risks
Registration order and event replay depend on consistent locking with the filesystem frontend. Stubbed merge functions are acceptable because kernel coverage reads raw counters directly; changing compiler expectations around merge callbacks could require real implementations.

## Test/build signals
Successful build requires all compiler-emitted gcov symbols to resolve. Runtime signals include the `version magic` printk, module/object coverage entries appearing under debugfs, and absence of unresolved symbol failures for instrumented modules.
