# Research: sources/linux/tools/testing/rbtree/interval_tree_test.c

## Purpose
Wraps the kernel interval tree test implementation as a configurable user-space executable.

## Important APIs/Data Structures
Includes `../../../lib/interval_tree_test.c`, exposes `interval_tree_tests()`, parses options for node count, performance loops, searches, search loops, all-node search, max endpoint, and seed.

## Control Flow
`main()` parses `-n`, `-p`, `-q`, `-s`, `-a`, `-m`, and `-r`, initializes maple-tree support with `maple_tree_init()`, and calls `interval_tree_test_init()`/`interval_tree_test_exit()` through `interval_tree_tests()`.

## Dependencies
Depends on kernel math/logging shims, `shared.h`, `maple-shared.h`, and the inlined kernel interval-tree test source.

## Integration Points
Built by the rbtree Makefile as `interval_tree_test`; declared in `test.h` for suite use.

## Risks
Because it includes a kernel `.c` file directly, global variables such as `nnodes`, `nsearches`, `search_all`, and `seed` come from that included source. Option parsing must match those globals.

## Test/Build Signals
Build success verifies shim compatibility. Runtime pass/fail is determined by the included kernel test init/exit code and command-line workload parameters.
