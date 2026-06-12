# Research: sources/linux/tools/testing/shared/linux/rbtree.h

## Purpose
Forwards kernel rbtree API into userspace shared tests with local kernel helper compatibility.

## Important APIs/Data Structures
Defines `_TEST_RBTREE_H`, includes `linux/kernel.h`, and includes `../../../../include/linux/rbtree.h`.

## Control Flow
Userspace test code includes the shim and uses the real kernel rbtree declarations.

## Dependencies
Depends on local `linux/kernel.h` and kernel rbtree headers.

## Integration Points
Pairs with `rbtree-shim.c` and interval tree support.

## Risks
Kernel rbtree header dependency changes can expose missing compatibility macros.

## Test/Build Signals
Build and behavior of rbtree consumers validate the shim.
