# Research: sources/linux/tools/testing/radix-tree/multiorder.c

## Purpose
Exercises multi-order xarray/radix-tree entries, including iteration, marked iteration, and concurrent insert/delete/load races.

## Important APIs/Data Structures
Key entry points are `multiorder_checks()`, `multiorder_iteration()`, `multiorder_tagged_iteration()`, and a weak standalone `main()`. It uses `XA_STATE_ORDER`, `XA_STATE`, `xas_store()`, `xas_for_each()`, `xas_for_each_marked()`, `xa_set_mark()`, `xa_load()`, `xa_find()`, and test `struct item` records with `index` and `order`.

## Control Flow
The deterministic tests insert fixed indexes and orders, then restart iteration from each possible index and assert that the returned slot, mask, node shift, and item order match the expected multi-order range. Race tests spawn one creator/deleter thread and multiple RCU readers or load workers until `stop_iteration` is set.

## Dependencies
Depends on Linux radix-tree/xarray headers, pthreads, RCU test shims, and helpers from `test.h`/`test.c` such as `item_create()`, `item_delete_rcu()`, `item_sanity()`, `tag_tagged_items()`, and `item_kill_tree()`.

## Integration Points
Called from the radix-tree test suite through `multiorder_checks()` and can also run as a standalone binary via the weak `main()`. It validates xarray behavior used by the broader user-space radix-tree harness.

## Risks
The race tests scale thread counts from online CPUs and may be timing-sensitive. `stop_iteration` is a plain global shared across threads, so this is a stress harness rather than a formal data-race-free program. Failures abort via `assert()`.

## Test/Build Signals
Build requires the radix-tree test harness and pthread support. A pass is silent except verbose `printv()` output; assertion failures or hangs are the primary failure signals. The final call to `radix_tree_cpu_dead(0)` checks per-CPU cleanup handling.
