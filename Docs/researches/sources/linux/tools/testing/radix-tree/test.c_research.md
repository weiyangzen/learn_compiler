# Research: sources/linux/tools/testing/radix-tree/test.c

## Purpose
Implements shared radix-tree/xarray test helpers for item lifecycle, presence checks, gang scans, tag transfer, tag consistency verification, tree cleanup, and minimum-height assertions.

## Important APIs/Data Structures
Defines `struct item` operations (`item_create()`, `item_insert()`, `item_delete()`, `item_delete_rcu()`), tag wrappers (`item_tag_set()`, `item_tag_clear()`, `item_tag_get()`), scan helpers, `tag_tagged_items()`, recursive `verify_node()`, `verify_tag_consistency()`, `item_kill_tree()`, and `tree_verify_min_height()`.

## Control Flow
Most helpers wrap one kernel-style API call with assertions around test invariants. `tag_tagged_items()` walks marked xarray entries under lock, transfers a mark, pauses every batch, drops the lock, waits for an RCU barrier, and resumes. `verify_node()` recursively compares child tag bits with node/root tag state.

## Dependencies
Depends on Linux radix-tree internals exposed to the user-space test harness, bit operations, RCU callbacks, and C allocation/free routines.

## Integration Points
This is the central utility layer used by radix-tree tests such as tag checks, multi-order checks, IDR/IDA tests, and regression tests.

## Risks
The helpers assume all stored non-value entries are `struct item`; using them on trees containing other pointer types can corrupt memory. `item_kill_tree()` frees entries directly and should not be mixed with externally owned payloads.

## Test/Build Signals
Build success proves the internal radix-tree symbols are available. Runtime failures are assertion-heavy, with verbose diagnostics in tag verification paths.
