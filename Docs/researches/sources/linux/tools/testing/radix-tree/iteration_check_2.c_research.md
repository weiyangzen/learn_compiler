# Research: sources/linux/tools/testing/radix-tree/iteration_check_2.c

## Purpose
`iteration_check_2.c` verifies that deleting tagged XArray entries during RCU iteration does not make a tagged walker terminate before reaching a later stable tagged entry. It targets a specific regression where deletion could cause early completion.

## Important APIs/Data Structures
- `test_complete` is a volatile global stop flag shared by two worker threads.
- `iterator()` uses `XA_STATE`, `xas_for_each_marked()`, RCU read locking, and an assertion on `xas.xa_index`.
- `throbber()` repeatedly stores, marks, and erases entries 0 through 99.
- `iteration_test2()` owns the local `DEFINE_XARRAY(array)` and preloads index 100 as the stable tagged sentinel.

## Control Flow
`iteration_test2(test_duration)` initializes the XArray with a tagged value at index 100, starts the iterator and throbber threads, sleeps for the requested duration, stops both threads, joins them, and destroys the array. The iterator repeatedly scans tagged entries from zero; after each scan it asserts that the final iterator index reached at least 100. The throbber continuously creates and deletes lower-index tagged entries to challenge iteration state.

## Dependencies
The file depends on pthreads, local `test.h` XArray/RCU wrappers, `xa_store()`, `xa_set_mark()`, `xa_erase()`, `xa_destroy()`, and `xa_mk_value()`.

## Integration Points
`main.c` calls `iteration_test2(10 + 90 * long_run)` after the broader iteration stress tests. It complements `iteration_check.c` by asserting a precise postcondition rather than only surviving concurrent activity.

## Risks
The sentinel assertion relies on the stable index 100 entry remaining present and tagged. Any change that lets the throbber erase index 100 or changes iterator final-index semantics would invalidate the test. Like other concurrency checks, it is duration-based and may not reproduce all timing-sensitive failures on every run.

## Test/Build Signals
The test announces itself through `printv()`. Success means both threads join and `xa_destroy()` completes. Failure is typically an assertion if the tagged scan ends before index 100, or a pthread creation/join error.
