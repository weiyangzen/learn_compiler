# Research: sources/linux/kernel/kcsan/debugfs.c

## Purpose
`kcsan/debugfs.c` exposes KCSAN runtime state through debugfs, including enable/disable control, counters, a report filter list, and a core fast-path microbenchmark trigger.

## Important APIs/Data Structures
- `kcsan_counters[]` stores the global counters declared in `kcsan.h`.
- `counter_names[]` maps counter IDs to debugfs display names.
- `report_filterlist` stores function start addresses, capacity, sorted state, and whitelist/blacklist mode.
- `kcsan_skip_report_debugfs()` maps an instruction address to its function start and applies the filter list.
- `insert_report_filterlist()` resolves function names with `kallsyms_lookup_name()` and grows the address array outside the raw spinlock.
- `debugfs_write()` accepts commands: `on`, `off`, `microbench=<iters>`, `whitelist`, `blacklist`, and `!<function>`.

## Control Flow
Reading the debugfs file prints current enablement, all counters, filter mode, and filter function names. Writing simple commands toggles `kcsan_enabled` or filter mode. Writing `!function` resolves and inserts a function address into the filter list. The filter list is lazily sorted on first lookup after mutation so reporting can use binary search.

The microbenchmark temporarily resets the current KCSAN context, disables global KCSAN reporting, repeatedly calls `__kcsan_check_access()` with synthetic addresses/types, logs cycle count, and restores the previous context and enable state.

## Dependencies
- Debugfs, seq-file/single-open helpers, userspace copy, raw spinlocks, sorting and binary search.
- Kallsyms lookup for function-name insertion and function-boundary matching.
- `kcsan_enabled`, `__kcsan_check_access()`, and counters from the core runtime.

## Integration Points
- Reporting code calls `kcsan_skip_report_debugfs()` to honor user-configured report filters.
- Users and tests inspect `/sys/kernel/debug/kcsan` for live counters and enable state.
- `late_initcall(kcsan_debugfs_init)` creates the debugfs file.

## Risks
- Function filters depend on kallsyms availability and symbol naming; unresolved names fail with `-ENOENT`.
- The filter list does not deduplicate entries, so repeated writes can waste capacity and lookup time.
- `microbench` deliberately alters current task KCSAN state while running and should not be treated as a workload benchmark.
- Raw spinlock sections must not allocate memory, so allocation/retry logic must remain carefully separated.

## Test/Build Signals
- Debugfs file `kcsan` should appear with mode `0644`.
- Reading shows all `KCSAN_COUNTER_COUNT` counters; the static assert catches mapping drift at build time.
- Writing invalid commands returns `-EINVAL`; invalid function filters return `-ENOENT`.
