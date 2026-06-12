# Research: sources/linux/tools/testing/shared/linux/interval_tree_generic.h

## Purpose
Forwards generic interval tree macro definitions from the kernel include tree into userspace tests.

## Important APIs/Data Structures
Includes `../../../../include/linux/interval_tree_generic.h`.

## Control Flow
Kernel-style generic interval tree declarations are expanded in userspace consumers.

## Dependencies
Depends on rbtree and kernel macro shims required by the generic header.

## Integration Points
Supports generated/specialized interval tree definitions in shared tests.

## Risks
Macro-heavy kernel headers may expose missing userspace definitions as compile errors.

## Test/Build Signals
Build success of code instantiating generic interval trees validates this file.
