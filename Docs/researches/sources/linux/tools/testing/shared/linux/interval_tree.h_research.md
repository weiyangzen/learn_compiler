# Research: sources/linux/tools/testing/shared/linux/interval_tree.h

## Purpose
Provides the interval tree API to userspace shared tests by forwarding to the kernel header with a local include guard.

## Important APIs/Data Structures
Defines `_TEST_INTERVAL_TREE_H` and includes `../../../../include/linux/interval_tree.h`.

## Control Flow
Consumers include this shim, then use kernel interval tree types and helpers with the shim implementation object.

## Dependencies
Depends on kernel interval tree headers and supporting rbtree/kernel type shims.

## Integration Points
Pairs with `interval_tree-shim.c` to compile and test interval tree code in userspace.

## Risks
Header guard or dependency mismatches can cause duplicate definitions or missing kernel primitives.

## Test/Build Signals
Compilation and execution of interval tree userspace tests validate the shim.
