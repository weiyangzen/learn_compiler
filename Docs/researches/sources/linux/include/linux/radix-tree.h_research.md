# Research: sources/linux/include/linux/radix-tree.h

## Purpose
This header preserves the legacy radix-tree API on top of the newer XArray implementation. It supplies compatibility types, constants, lookup/update/tag APIs, preload support, and iteration helpers.

## Important APIs/data structures
`radix_tree_root` aliases `xarray`, and `radix_tree_node` aliases `xa_node`. `struct radix_tree_preload` manages per-CPU preallocated nodes protected by a local lock. Constants describe entry tag bits, internal nodes, map size, tags, maximum path depth, IDR flag, and root tag shift. `struct radix_tree_iter` tracks chunked iteration. APIs include insert, lookup, lookup slot, replace, delete, gang lookup, preload, tag set/clear/get, tagged gang lookup, `idr_get_free`, and iterator helpers/macros.

## Control flow
Users initialize a root, optionally preload nodes, insert entries by index, look up entries or slots, mutate tags, and iterate over populated or tagged chunks. Lockless lookup is allowed for documented APIs under RCU, but updates require external synchronization.

## Dependencies
The header includes bit operations, GFP types, list, lockdep, math, percpu, preemption, RCU, spinlocks, types, XArray, and local locks. It relies heavily on RCU pointer accessors for safe slot dereference.

## Integration points
Legacy kernel subsystems that still call radix-tree APIs use this header while storage is backed by XArray internals. IDR allocation also uses radix-tree-compatible helpers.

## Risks
Slot low bits encode exceptional/internal/value entries; storing unaligned pointers or mishandling `radix_tree_deref_retry()` can break traversal. RCU lookup protects the tree structure but not object lifetimes unless callers arrange RCU-safe freeing or other references.

## Test/build signals
Signals include compiling legacy radix-tree users against XArray aliases, radix tree unit tests, tagged iteration tests, IDR allocation tests, and concurrency tests with RCU readers racing insert/delete paths.
