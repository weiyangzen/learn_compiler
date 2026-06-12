# Research: sources/linux/fs/sysfs/file.c

## Purpose
`file.c` implements sysfs regular text attributes, binary attributes, notifications, file ownership changes, active-protection escape helpers, and `sysfs_emit()` formatting helpers. It is the main adapter between kobject `sysfs_ops` / `bin_attribute` callbacks and kernfs file operations.

## Important APIs/data structures
Important exported APIs include `sysfs_notify()`, `sysfs_create_file_ns()`, `sysfs_create_files()`, `sysfs_add_file_to_group()`, `sysfs_chmod_file()`, `sysfs_break_active_protection()`, `sysfs_unbreak_active_protection()`, `sysfs_remove_file_ns()`, `sysfs_remove_file_self()`, `sysfs_remove_files()`, `sysfs_remove_file_from_group()`, `sysfs_create_bin_file()`, `sysfs_remove_bin_file()`, `sysfs_change_owner()`, `sysfs_emit()`, `sysfs_emit_at()`, and `sysfs_bin_attr_simple_read()`. Internally, several `kernfs_ops` tables select read/write/seq/prealloc/binary/mmap behavior.

## Control flow
For text attributes, kernfs calls either `sysfs_kf_seq_show()` or preallocated-buffer `sysfs_kf_read()` for reads, and `sysfs_kf_write()` for writes. These locate the parent kobject from the kernfs node and call `kobj->ktype->sysfs_ops->show()` or `store()`. For binary attributes, `sysfs_kf_bin_read()`, `write()`, `mmap()`, `llseek()`, and `open()` delegate to `bin_attribute` methods while respecting declared sizes.

Creation flows through `sysfs_add_file_mode_ns()` or `sysfs_add_bin_file_mode_ns()`, which choose a `kernfs_ops` table based on callbacks and permissions, then call `__kernfs_create_file()`. Removal flows through kernfs name removal or self-removal. Ownership helpers find kernfs nodes and apply `kernfs_setattr()`.

## Dependencies
The file depends on kobjects, ktypes, kernfs, seq_file, mm/VMA support for binary mmap, namespace tags, lockdep keys embedded in attributes, and sysfs group helpers declared in public headers.

## Integration points
Driver and subsystem attributes enter through `sysfs_create_file*()` and group code calls the lower-level add helpers. Polling users and drivers use `sysfs_notify()`. `sysfs_change_owner()` coordinates with default groups from the kobject type.

## Risks
Sysfs text files are PAGE_SIZE-oriented; `show()` callbacks returning too much data are truncated with a diagnostic. Preallocated reads require the kernfs prealloc buffer. Active-protection break/unbreak must be paired to avoid stuck references. Binary callbacks must honor bounds and lifetime rules. Owner changes only cover standard ktype/default group entries, not arbitrary subsystem-created extras.

## Test/build signals
Test signals include attribute read/write, binary read/write/mmap/llseek, notifications waking pollers, owner/mode changes, self-removing attributes, lockdep-enabled builds, and duplicate-file creation paths.
