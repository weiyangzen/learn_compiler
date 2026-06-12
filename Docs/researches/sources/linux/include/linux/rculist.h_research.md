# Research: sources/linux/include/linux/rculist.h

## Purpose
This header provides RCU-safe list and hlist manipulation/traversal primitives for standard Linux linked lists.

## Important APIs/data structures
It defines `INIT_LIST_HEAD_RCU`, RCU-safe next/prev access macros, list traversal macros, mutation helpers such as `list_add_rcu`, `list_add_tail_rcu`, `list_del_rcu`, `list_bidir_del_rcu`, `list_replace_rcu`, splice helpers, and entry iteration macros. For hlists it defines delete, replace, swap, add-head/tail/before/behind, and RCU traversal macros including BH and no-trace variants.

## Control flow
Writers serialize with other writers, prepare node pointers, and publish new links with `rcu_assign_pointer()`. Readers traverse with `rcu_dereference()` or raw RCU dereference inside an RCU read-side section. Deleted nodes are left sufficiently intact for readers and must be freed only after an RCU grace period.

## Dependencies
It is available under `__KERNEL__` and includes list and RCU update headers. Optional `CONFIG_PROVE_RCU_LIST` adds traversal checks.

## Integration points
This is the core list API for RCU-protected registries, hash tables, notifier-like structures, network tables, and subsystem object lists.

## Risks
Mixing normal list deletion with RCU traversal can poison pointers that readers still need. Bidirectional RCU traversal requires `list_bidir_del_rcu()` consistently. The helpers protect list links, not the lifetime of containing objects unless callers use RCU-delayed freeing or references.

## Test/build signals
Signals include list debug and RCU lockdep builds, concurrent traversal/mutation stress, grace-period-delayed free tests, splice behavior with synchronization callbacks, and hlist add/delete/replace traversal tests.
