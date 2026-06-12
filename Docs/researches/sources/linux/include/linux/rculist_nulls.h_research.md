# Research: sources/linux/include/linux/rculist_nulls.h

## Purpose
This header provides RCU-safe helpers for nulls-terminated hash lists, where special null markers allow lockless readers to detect bucket changes and restart lookups.

## Important APIs/data structures
Helpers include `hlist_nulls_del_init_rcu()`, RCU first/next/pprev pointer macros, `hlist_nulls_del_rcu()`, `hlist_nulls_add_head_rcu()`, `hlist_nulls_add_tail_rcu()`, `hlist_nulls_add_fake()`, `hlist_nulls_replace_rcu()`, and `hlist_nulls_replace_init_rcu()`. Traversal macros include `hlist_nulls_for_each_entry_rcu()` and `hlist_nulls_for_each_entry_safe()`.

## Control flow
Writers serialize with other writers, update list links, and publish new or replacement nodes with `rcu_assign_pointer()`. Readers traverse under RCU until `is_a_nulls(pos)` signals the nulls marker, using barriers to avoid compiler caching when lookup loops restart.

## Dependencies
It is kernel-only and includes `linux/list_nulls.h` plus `linux/rcupdate.h`. It relies on nulls marker encoding and RCU primitives.

## Integration points
RCU hash tables that need restartable lockless lookup use nulls lists, especially where an element can move between buckets during concurrent lookup.

## Risks
Readers must understand and validate nulls markers, or they may treat a bucket transition as end-of-list. Deleted entries cannot be immediately freed. `hlist_nulls_add_fake()` creates a special state intended only to make later deletion work.

## Test/build signals
Signals include concurrent hash lookup tests with bucket moves, add/delete/replace operations under RCU, restart behavior when null markers mismatch, and delayed-free validation.
