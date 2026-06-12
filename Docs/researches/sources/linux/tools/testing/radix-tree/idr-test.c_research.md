# Research: sources/linux/tools/testing/radix-tree/idr-test.c

## Purpose
`idr-test.c` tests the userspace-adapted kernel IDR and IDA APIs. It covers allocation boundaries, cyclic allocation, NULL entries, replacement, 32-bit IDs, iteration, preload behavior, random IDA operations, concurrency, and direct inclusion of the kernel `test_ida.c` tests.

## Important APIs/Data Structures
- IDR tests use `DEFINE_IDR`, `IDR_INIT_BASE`, `idr_alloc()`, `idr_alloc_cyclic()`, `idr_alloc_u32()`, `idr_find()`, `idr_get_next()`, `idr_for_each()`, `idr_for_each_entry()`, `idr_replace()`, `idr_remove()`, and `idr_destroy()`.
- IDA tests use `DEFINE_IDA`, `ida_alloc()`, `ida_alloc_min()`, `ida_alloc_max()`, `ida_alloc_range()`, `ida_free()`, `ida_destroy()`, and `ida_is_empty()`.
- `find_idr` is a global IDR used for an RCU/concurrency lookup test.
- The file includes `../../../lib/test_ida.c` after defining module macros and `dump_stack()` substitutions so kernel IDA unit tests can run in userspace.

## Control Flow
`idr_checks()` runs the core IDR suite: bulk allocation/free, edge removals, cyclic wraparound near `INT_MAX`, base-specific get-next tests, u32 handle tests, alignment/iteration tests, and a concurrent find test. `ida_tests()` runs local user IDA checks, the included kernel `ida_checks()`, `ida_exit()`, and threaded IDA stress tests. The weak `main()` initializes RCU and radix-tree support, executes IDR and IDA suites, performs CPU-dead cleanup, waits for RCU, reports leaks, and unregisters the thread.

## Dependencies
The file depends on Linux bitmap, IDR, slab, kernel, and errno compatibility headers, pthreads, RCU test harness support, and local item helpers from `test.h`. The direct inclusion of `test_ida.c` also depends on local macro shims for module annotations and stack dumping.

## Integration Points
`main.c` calls `idr_checks()` and `ida_tests()` as part of the comprehensive test binary, while this file's weak `main()` enables standalone `idr-test` builds. The Makefile links `idr-test` from `idr-test.o` plus core objects.

## Risks
Several tests are time-based, including 10-second IDR find races and repeated random IDA checks. They can be slow or flaky on heavily loaded systems if timing assumptions change. The file intentionally tests warnings for IDs greater than `INT_MAX`; expected warning text should not be mistaken for failure. Directly including kernel test source can introduce build breakage when upstream test internals change.

## Test/Build Signals
Success is mostly silent because failures use `assert()`, `BUG_ON()`, `IDA_BUG_ON()`, `abort()`, or process exit. The standalone binary should return zero, possibly printing expected warnings around high u32 IDs and `nr_allocated` if a leak remains.
