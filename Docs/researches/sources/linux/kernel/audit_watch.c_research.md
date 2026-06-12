# Research: sources/linux/kernel/audit_watch.c

## Purpose

`audit_watch.c` implements audit watches for specific pathnames and provides executable rule duplication/comparison helpers that build on fsnotify marks. Watches track parent directories and update inode-based audit rules when watched children are created, moved, deleted, or when parents disappear.

## Important APIs and Data Structures

- `struct audit_watch` stores refcount, device/inode identity, insertion path, parent pointer, parent watch-list node, and per-watch rule list.
- `struct audit_parent` stores the list of child watches and the fsnotify mark on the parent inode.
- `audit_to_watch()` validates and creates a temporary watch for an `AUDIT_WATCH` field.
- `audit_add_watch()` resolves the parent, finds or creates an `audit_parent`, attaches the watch/rule, and selects the inode hash list.
- `audit_remove_watch_rule()` detaches a rule and destroys parent marks when no watches remain.
- `audit_update_watch()` rewrites rules when fsnotify reports matching child changes.
- `audit_dupe_exe()` and `audit_exe_compare()` support `AUDIT_EXE` rule duplication and current executable matching.

## Control Flow

Rule parsing calls `audit_to_watch()`, which only accepts absolute non-directory paths on exit or io_uring-exit filter lists and rejects conflicts with inode/tree/watch state. Adding the rule calls `audit_add_watch()`, temporarily drops `audit_filter_mutex` for path lookup, resolves the parent and current child identity, creates or reuses a parent fsnotify mark, attaches the watch, and returns the inode hash bucket.

When fsnotify reports create/move/delete events on a parent, `audit_watch_handle_event()` calls `audit_update_watch()` with new or unset device/inode values. `audit_update_watch()` holds `audit_filter_mutex`, finds the matching watch by final path component, duplicates the watch and all associated rules, replaces list/hash entries using RCU, removes old exe marks if present, and frees old rules after an RCU grace period. Parent deletion/unmount/move removes all associated watches and rules.

`audit_exe_compare()` runs only for the current task, obtains `current->mm` executable file, and compares its inode/dev against the fsnotify mark stored on the rule.

## Dependencies

This file depends on fsnotify backend APIs, path lookup, file/mm executable lookup, refcounting, audit rule duplication/deletion, `audit_filter_mutex`, audit inode hash buckets, audit config logging, and `audit_fsnotify.c` mark APIs.

## Integration Points

`auditfilter.c` uses watch creation/add/remove APIs for `AUDIT_WATCH` rules and executable helpers for `AUDIT_EXE` rules. Runtime syscall filtering uses inode hash lists populated by watch updates. Fsnotify event callbacks keep rule inode fields synchronized with filesystem changes.

## Risks

Rule rewriting on filesystem events is race-prone: the code must duplicate rules because RCU readers may be traversing old entries. Dropping `audit_filter_mutex` for path lookup during add requires an extra watch reference because `krule->watch` can be replaced. Parent mark lifetime is shared by multiple watches; removing the last watch must destroy the mark only after safe reference handling. If rule duplication fails during update, the code panics or removes affected rules to avoid stale filtering.

## Test and Build Signals

Build signal is `CONFIG_AUDITSYSCALL`. Runtime signals include adding/removing watch rules, inode hash updates after create/delete/rename of watched path, removal logs when parent disappears, executable filter matching for current tasks, and no RCU/list/refcount warnings during concurrent auditctl and filesystem activity.
