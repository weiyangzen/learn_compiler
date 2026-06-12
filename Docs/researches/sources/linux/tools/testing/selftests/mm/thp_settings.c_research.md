# Research: sources/linux/tools/testing/selftests/mm/thp_settings.c

## Purpose
This helper implementation reads, writes, saves, restores, and stacks Transparent Huge Page sysfs settings for mm selftests. It abstracts global THP policy, per-order anonymous and shmem policy, khugepaged knobs, zero-page use, and optional block-device read-ahead state.

## Important APIs/data structures
The file implements the API declared in `thp_settings.h`: `read_file()`, `read_num()`, `write_num()`, `thp_read_string()`, `thp_write_string()`, `thp_read_num()`, `thp_write_num()`, `thp_read_settings()`, `thp_write_settings()`, `thp_current_settings()`, `thp_push_settings()`, `thp_pop_settings()`, `thp_restore_settings()`, `thp_save_settings()`, `thp_set_read_ahead_path()`, `thp_supported_orders()`, `thp_shmem_supported_orders()`, `thp_available()`, and `thp_is_enabled()`. Internal string tables map sysfs text to enums.

## Control flow
Readers construct paths under `/sys/kernel/mm/transparent_hugepage/`, parse bracketed current values, and fill a `struct thp_settings`. Writers emit enum-selected strings and numeric values back to sysfs for global, khugepaged, per-order, and shmem settings. A small stack supports nested temporary settings, while `saved_settings` records a restore point.

## Dependencies
It depends on `vm_util.h` for `write_file()`, standard file I/O, `PATH_MAX`, `getpagesize()`, and the THP sysfs layout. Tests using write paths generally require privileges to modify THP sysfs.

## Integration points
THP-related tests such as `prctl_thp_disable.c`, `soft-dirty.c`, `split_huge_page_test.c`, and `transhuge-stress.c` use these helpers to check availability or temporarily modify policy. The file is the shared state-management layer for THP selftests.

## Risks
The helpers mutate global kernel policy and exit on many parse or path errors, so callers must save and restore around changes. `thp_pop_settings()` writes the new top of stack after decrementing; popping the last pushed setting would call `thp_current_settings()` with an empty stack and fail, so callers must use the stack deliberately. Per-order support probing depends on current sysfs directory names.

## Test/build signals
Build success requires the matching header and vm utility helpers. Runtime success is indirect: callers can save, write, and restore settings without parse failures, and `thp_is_enabled()` reflects `always` or `madvise`. Failures usually print path, parse, or stack-depth errors and exit.
