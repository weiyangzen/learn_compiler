# Research: sources/linux/tools/testing/shared/linux/rbtree_augmented.h

## Purpose
Forwards augmented rbtree helpers into userspace shared tests.

## Important APIs/Data Structures
Defines `_TEST_RBTREE_AUGMENTED_H` and includes `../../../../include/linux/rbtree_augmented.h`.

## Control Flow
Consumers instantiate augmented rbtree callbacks/macros using the kernel header through the shim include path.

## Dependencies
Depends on rbtree type and kernel macro shims.

## Integration Points
Needed by interval tree and other augmented rbtree users in shared tests.

## Risks
Macro expansion failures can occur if supporting kernel helpers are absent in userspace.

## Test/Build Signals
Successful compilation of augmented-tree users is the validation signal.
