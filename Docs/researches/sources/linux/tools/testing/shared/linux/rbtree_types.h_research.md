# Research: sources/linux/tools/testing/shared/linux/rbtree_types.h

## Purpose
Forwards rbtree type definitions to userspace shared tests.

## Important APIs/Data Structures
Defines `_TEST_RBTREE_TYPES_H` and includes `../../../../include/linux/rbtree_types.h`.

## Control Flow
Code requiring only rbtree structs includes this shim and receives kernel type layouts.

## Dependencies
Depends on the real kernel type header and any primitive type shims it uses.

## Integration Points
Supports low-level rbtree, interval tree, and VMA structures compiled outside the kernel.

## Risks
Type layout must remain identical to kernel headers; stale shims can cause compile failures.

## Test/Build Signals
Consumer build success validates this header.
