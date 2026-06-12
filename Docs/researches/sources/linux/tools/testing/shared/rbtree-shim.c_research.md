# Research: sources/linux/tools/testing/shared/rbtree-shim.c

## Purpose
Builds the kernel rbtree implementation for userspace shared tests.

## Important APIs/Data Structures
Includes `../../../lib/rbtree.c` directly.

## Control Flow
Compilation of this shim turns the kernel rbtree library source into a userspace object using local include-path shims.

## Dependencies
Depends on the kernel rbtree source and shared headers satisfying required kernel primitives.

## Integration Points
Provides rbtree functions for interval tree, maple/VMA, and other shared tests.

## Risks
Any new rbtree dependency must be mirrored by userspace compatibility headers.

## Test/Build Signals
Successful compilation and rbtree consumer tests validate the shim.
