# Research: sources/linux/tools/testing/rbtree/Makefile

## Purpose
Builds user-space red-black tree and interval tree test binaries against kernel library sources and local shims.

## Important APIs/Data Structures
Defines `TARGETS = rbtree_test interval_tree_test`, shared object lists, dependencies on rbtree/interval-tree headers and kernel library `.c` files, and DEBUG-driven `CFLAGS += -g`.

## Control Flow
The `targets` rule builds both binaries through `../shared/shared.mk`. Object-specific rules map `rbtree_test.o` to `../../../lib/rbtree_test.c` and `interval_tree_test.o` to `../../../lib/interval_tree_test.c`, with interval span iteration enabled via `CONFIG_INTERVAL_TREE_SPAN_ITER`.

## Dependencies
Depends on the kernel `tools/testing/shared` make infrastructure, rbtree and interval-tree headers, and shim objects such as `maple-shim.o`.

## Integration Points
This is the build integration point for the rbtree user-space tests under `tools/testing`.

## Risks
Relative paths must remain correct. The `clean` rule also removes generated radix-tree/idr artifacts, so changes should avoid deleting unrelated user outputs.

## Test/Build Signals
`make targets` should produce `rbtree_test` and `interval_tree_test`; `make clean` removes binaries and local objects.
