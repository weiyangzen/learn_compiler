# Research: sources/linux/tools/testing/rbtree/test.h

## Purpose
Declares suite entry points for user-space rbtree and interval-tree tests.

## Important APIs/Data Structures
Exports `rbtree_tests()` and `interval_tree_tests()`.

## Control Flow
No runtime flow; this is a tiny declaration header.

## Dependencies
Depends on the two local wrapper implementations.

## Integration Points
Used by any combined test runner that wants to invoke both rbtree-related tests without directly including their source files.

## Risks
Any mismatch with wrapper implementations is caught at compile or link time.

## Test/Build Signals
Build-only signal; there are no standalone tests in the header.
