# Research: sources/linux/kernel/auditfilter.c

## Purpose

`auditfilter.c` owns audit rule translation, validation, storage, comparison, add/delete/list operations, generic non-syscall filtering, and LSM rule refresh. It bridges userspace `audit_rule_data` netlink payloads to internal `audit_krule` entries and maintains RCU-readable filter lists.

## Important APIs and Data Structures

- `audit_filter_list[]` is the RCU-traversed active filter list array.
- `audit_rules_list[]` preserves rule listing order for userspace.
- `audit_filter_mutex` serializes writes and blocking reads of rule data.
- `audit_data_to_entry()` converts userspace rule data to an `audit_entry`.
- `audit_krule_to_data()` converts internal rules back to userspace format.
- `audit_add_rule()` and `audit_del_rule()` mutate active rule lists.
- `audit_rule_change()` handles `AUDIT_ADD_RULE` and `AUDIT_DEL_RULE`.
- `audit_list_rules_send()` sends a multipart rules listing through a worker thread.
- `audit_filter()` evaluates user/exclude/fs-style filters outside syscall-specific code.
- Comparator helpers handle integer, UID, and GID comparisons.

## Control Flow

Rule add/delete begins in audit netlink handling and calls `audit_rule_change()`. The payload is parsed by `audit_data_to_entry()`, which validates list/action/field constraints, expands syscall classes, converts UIDs/GIDs in the current user namespace, unpacks LSM/path/filterkey/exe strings, initializes LSM rules, and delegates path fields to watch/tree/mark helpers. `audit_add_rule()` locks `audit_filter_mutex`, checks for duplicates, attaches watch/tree state when needed, assigns priority for exit lists, and inserts into both ordering and active lists with RCU operations. Deletion finds the matching rule, removes associated watch/tree/exe state, updates counters, deletes list nodes, and frees through `call_rcu()`.

Listing rules builds `audit_rule_data` snapshots while holding `audit_filter_mutex`, then sends them from a kthread to avoid deadlock with the requester. Filtering uses RCU traversal of the selected list, compares supported current-task fields, applies LSM matches, handles executable marks, and returns whether auditing should proceed.

## Dependencies

The file depends on audit UAPI structures, netlink reply helpers, RCU lists, mutexes, namespace-aware UID/GID conversion, LSM audit rule APIs, syscall class registration, watch/tree/fsnotify mark helpers, and audit core logging.

## Integration Points

`audit.c` invokes `audit_rule_change()`, `audit_list_rules_send()`, and `audit_filter()` for netlink commands and record filtering. `audit_watch.c`, `audit_fsnotify.c`, and `audit_tree.c` provide path-based rule backing stores. Syscall auditing code uses `audit_filter_list` and counters such as `audit_n_rules` and `audit_signals` under `CONFIG_AUDITSYSCALL`.

## Risks

The parser must reject invalid field/list/operator combinations or rules can become ambiguous. Rule data is RCU-read while writers replace copies, so direct mutation of live entries is unsafe except for data explicitly outside filtering. Watch/tree/exe ownership differs by temporary versus installed rules, making cleanup paths delicate. LSM policy reloads require duplicating and replacing rules; failures can remove rules and call `audit_panic()`.

## Test and Build Signals

Build signal is `CONFIG_AUDIT` for this object, with syscall-specific paths affected by `CONFIG_AUDITSYSCALL`. Runtime signals include successful add/delete/list of audit rules, duplicate detection, validation failures for invalid payloads, correct filtering of user/exclude messages, path/watch/tree/exe rule cleanup, and successful `audit_update_lsm_rules()` after LSM policy changes.
