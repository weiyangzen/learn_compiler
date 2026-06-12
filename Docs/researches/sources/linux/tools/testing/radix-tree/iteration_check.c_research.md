# Research: sources/linux/tools/testing/radix-tree/iteration_check.c

## Purpose
`iteration_check.c` stress-tests XArray iteration under concurrent insertion, deletion, tagging, and RCU grace periods. It targets races discovered by syzkaller involving iteration retries and multiorder entries.

## Important APIs/Data Structures
- A global `DEFINE_XARRAY(array)` is the shared test object.
- `my_item_insert()` uses `XA_STATE`, `xas_lock()`, `xas_set_order()`, `xas_find_conflict()`, `xas_store()`, `xas_set_mark()`, `xas_unlock()`, and `xas_nomem()` to insert the largest non-conflicting order at an index.
- Five pthread workers run tagged iteration, untagged iteration, insertion, random removal, and tag-copy work.
- Marks are defined as `TAG` (`XA_MARK_0`) and `NEW_TAG` (`XA_MARK_1`).

## Control Flow
`iteration_test(order, test_duration)` seeds three random streams, sets `max_order`, clears `test_complete`, starts five worker threads, sleeps for the requested duration, signals completion, joins all workers, and destroys remaining items. Tagged and untagged iterator threads repeatedly walk from index zero under RCU, call `xas_retry()` for deleted-node retries, and occasionally pause with `xas_pause()` around an RCU barrier. The remover erases random entries, and the tag worker repeatedly copies tags with `tag_tagged_items()`.

## Dependencies
The file depends on pthreads, the userspace XArray/radix-tree test harness in `test.h`, RCU helpers, random number support, item allocation/free helpers, and tag-copy helpers.

## Integration Points
`main.c` invokes this test twice: once with order `0` and once with order `7`. That integrates single-order and multiorder XArray stress into the comprehensive radix-tree userspace test run.

## Risks
The test is intentionally racy and time-based. A too-short duration may miss rare iteration bugs, while long runs increase test time. `test_complete` is a plain global boolean shared by threads, matching the lightweight test style but relying on the practical behavior of this userspace harness. Multiorder insertion frees the item only if all orders conflict, so item lifetime must stay aligned with `item_kill_tree()` cleanup.

## Test/Build Signals
Runtime starts with a `printv()` message naming regular or multiorder iteration tests. Failures usually appear as assertions, aborts, pthread creation/join errors, memory leaks, or crashes during concurrent XArray operations. A clean run returns to the caller after `item_kill_tree(&array)`.
