# Research: sources/linux/kernel/audit_fsnotify.c

## Purpose

`audit_fsnotify.c` implements fsnotify-backed audit marks used primarily for executable path filtering. Each mark tracks a path's parent directory while storing the child inode/dev identity and updates or removes the audit rule when filesystem events change that identity.

## Important APIs and Data Structures

- `struct audit_fsnotify_mark` stores child `dev`, child `ino`, insertion `path`, embedded `fsnotify_mark`, and owning `audit_krule`.
- `audit_alloc_mark()` validates an absolute non-directory path, resolves its parent/child, allocates a mark, records child identity, and attaches an fsnotify inode mark to the parent directory.
- `audit_mark_path()` returns the stored path for rule serialization/logging.
- `audit_mark_compare()` compares a mark against inode/dev values, returning false for unset inode.
- `audit_remove_mark()` and `audit_remove_mark_rule()` destroy marks.
- `audit_mark_handle_event()` updates mark identity or autoremove rules in response to fsnotify events.

## Control Flow

Rule parsing calls `audit_alloc_mark()` for `AUDIT_EXE` fields. The function resolves the parent via `kern_path_parent()`, rejects missing child dentries, initializes an fsnotify mark for create/move/delete/self events, and attaches it to the parent inode. During fsnotify callbacks, create/move/delete events first compare the event dentry name against the stored path's final component. Matching events update the stored inode/dev, while delete-self, unmount, or move-self events trigger rule autoremove through `audit_del_rule()`.

## Dependencies

The file depends on fsnotify backend APIs, path lookup, dentries/inodes, audit rule deletion/logging, `audit_compare_dname_path()`, LSM/security includes, and the global audit state for config-change records.

## Integration Points

`auditfilter.c` creates marks for `AUDIT_EXE` rules and duplicates/removes them through `audit_dupe_exe()` and mark removal helpers in `audit_watch.c`. Runtime filtering uses `audit_exe_compare()` from the watch file, which calls `audit_mark_compare()` against the current task's executable inode. Config-change logging uses audit core formatting helpers.

## Risks

The mark watches the parent while storing child identity, so path comparison must correctly handle final components. Races with create/delete/move are handled by updating inode/dev rather than holding a stable child mark. Autoremoval calls into rule deletion from fsnotify context, making audit filter locking and RCU behavior important. Allocation failure during rule setup rejects the rule.

## Test and Build Signals

Build signal is inclusion with `CONFIG_AUDITSYSCALL`. Runtime signals include successful add/remove of executable audit rules, correct matching after executable replacement, autoremove on parent deletion/unmount/move, and config-change logs for autoremove events.
