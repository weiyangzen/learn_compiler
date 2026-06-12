# Research: sources/linux/tools/testing/rbtree/rbtree_test.c

## Purpose
Wraps the kernel red-black tree test implementation as a user-space executable with tunable workload sizes.

## Important APIs/Data Structures
Includes `../../../lib/rbtree_test.c`, exports `rbtree_tests()`, and parses `-n`, `-p`, `-c`, and `-r` into included globals such as `nnodes`, `perf_loops`, `check_loops`, and `seed`.

## Control Flow
`main()` handles arguments, then `rbtree_tests()` calls `rbtree_test_init()` followed by `rbtree_test_exit()`.

## Dependencies
Depends on kernel shim headers (`linux/init.h`, `linux/math64.h`, `linux/kern_levels.h`) and `shared.h`.

## Integration Points
Built by the rbtree Makefile as `rbtree_test`; can also be invoked from a suite via the declaration in `test.h`.

## Risks
Direct inclusion of the kernel test implementation makes this sensitive to upstream global-name and init/exit signature changes.

## Test/Build Signals
Successful build and a zero exit from `rbtree_test` are the primary signals. The options can increase runtime substantially.
