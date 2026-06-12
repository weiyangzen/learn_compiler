# Research: sources/linux/tools/testing/radix-tree/regression4.c

## Purpose
Stress-tests concurrent lookup stability while another thread repeatedly inserts and deletes a neighboring radix-tree entry.

## Important APIs/Data Structures
Defines static `obj0`, `obj1`, `mt_tree`, a pthread barrier, `reader_fn()`, `writer_fn()`, and `regression4_test()`.

## Control Flow
`regression4_test()` inserts `obj0` at index 0, starts a reader and writer, and joins both. The reader repeatedly RCU-lookups index 0 and aborts if it is not `obj0`; the writer repeatedly inserts and deletes index 1.

## Dependencies
Depends on pthreads, RCU test registration, and radix-tree insert/delete/lookup APIs.

## Integration Points
Part of the radix-tree regression collection. It specifically checks that root or node updates caused by adjacent entries do not corrupt stable lookups.

## Risks
The tree is static and index 0 is not removed at test end, so repeated use in the same process depends on the surrounding harness expectations. Abort messages include the iteration and bad pointer.

## Test/Build Signals
Expected to print start/pass messages under verbosity and finish after one million iterations per thread. Build requires pthread support.
