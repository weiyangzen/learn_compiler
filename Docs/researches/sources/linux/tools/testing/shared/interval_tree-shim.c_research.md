# Research: sources/linux/tools/testing/shared/interval_tree-shim.c

## Purpose
Pulls the kernel interval tree implementation into the userspace shared test build.

## Important APIs/Data Structures
Includes `../../../lib/interval_tree.c` directly and exports whatever interval tree symbols that file defines.

## Control Flow
Compilation of this shim compiles the kernel library source in the userspace testing environment with local header shims.

## Dependencies
Depends on relative kernel library source and shared linux header shims for required kernel types/macros.

## Integration Points
Provides interval tree implementation objects to userspace tests without duplicating kernel code.

## Risks
Direct inclusion can break when kernel library dependencies change or header shims fall behind.

## Test/Build Signals
Successful compilation means the shim headers satisfy the interval tree implementation dependencies.
