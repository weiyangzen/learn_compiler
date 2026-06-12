# Research: sources/linux/kernel/audit_tree.c

## Purpose

`audit_tree.c` implements recursive directory tree auditing. It maps audit tree rules to fsnotify marks on inodes, groups marked inodes into reference-counted chunks, supports tree trimming and mount equivalence tagging, and removes rules when watched tree roots disappear.

## Important APIs and Data Structures

- `struct audit_tree` represents a watched directory tree with refcount, removal state, root chunk, chunk/rule/global lists, same-root links, and pathname.
- `struct audit_chunk` attaches one fsnotify mark to one inode and records all owning audit trees through flexible `owners[]` nodes.
- `struct audit_tree_mark` embeds an `fsnotify_mark` and points to the current chunk.
- Global lists include `tree_list` for active trees and `prune_list` for asynchronously pruned trees.
- `audit_make_tree()` creates a temporary tree from an `AUDIT_DIR` rule field.
- `audit_add_tree_rule()` installs a tree rule, resolves the path, collects mount paths, tags inodes, and attaches the rule.
- `audit_remove_tree_rule()`, `audit_trim_trees()`, `audit_tag_tree()`, and `audit_kill_trees()` mutate tree state.
- `audit_tree_lookup()` and `audit_tree_match()` support runtime inode filtering.

## Control Flow

Adding a tree rule begins with `audit_make_tree()` during rule parsing. `audit_add_tree_rule()` either reuses an existing tree with the same path or adds a new tree to `tree_list`, launches the prune thread if needed, resolves the path, collects relevant mount paths, and calls `tag_chunk()` for each inode. `tag_chunk()` creates a new chunk/mark or replaces an existing chunk with one more owner, publishing replacements under `hash_lock` and fsnotify group locking so RCU readers see fully initialized chunks.

Runtime lookup uses a hash key derived from the inode fsnotify mark anchor. `audit_tree_lookup()` runs under RCU, finds a matching chunk, increments its refs, and later `audit_put_chunk()` drops them. `audit_tree_match()` checks whether a chunk contains a target tree owner.

Removal can happen explicitly through rule deletion, trim, or asynchronously when marks are evicted. Trees with no rules or missing roots are moved to `prune_list`; `prune_tree_thread()` serializes with audit control and prunes chunks. `audit_trim_trees()` recomputes which chunks still belong to a path and removes stale tagged entries. `audit_tag_tree()` implements mount equivalence by tagging matching existing trees under a new path set.

## Dependencies

The file depends on fsnotify marks/groups, path lookup, mount path collection helpers, kthreads, RCU, refcounts, spinlocks, `audit_filter_mutex`, audit config logging, and audit context killed-tree lists.

## Integration Points

`auditfilter.c` calls tree creation/add/remove and serializes rule list changes with `audit_filter_mutex`. Runtime syscall auditing collects chunks from inodes and later matches them against rule trees. `audit.c` exposes `AUDIT_TRIM` and `AUDIT_MAKE_EQUIV` netlink operations that call `audit_trim_trees()` and `audit_tag_tree()`.

## Risks

This file has complex lifetime rules: chunks are replaced rather than modified in place, marks hold chunk refs, and RCU readers can observe old chunks until grace periods finish. Lock ordering across `audit_filter_mutex`, `hash_lock`, fsnotify group locks, and audit control locking is critical. Partial tagging failures require rollback via the high bit in `audit_node.index`. Root eviction can remove associated rules, so rule deletion and logging must be synchronized.

## Test and Build Signals

Build signal is `CONFIG_AUDITSYSCALL`. Runtime signals include adding/removing `AUDIT_DIR` rules, matching files under watched trees, tree trimming after path changes, mount equivalence updates through `AUDIT_MAKE_EQUIV`, clean prune thread operation, and absence of RCU/list corruption under filesystem rename/unmount/delete stress.
