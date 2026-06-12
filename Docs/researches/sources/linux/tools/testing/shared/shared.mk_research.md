# Research: sources/linux/tools/testing/shared/shared.mk

## Purpose
Provides common make variables and rules for userspace tests that compile selected kernel sources with shared compatibility shims.

## Important APIs/Data Structures
Defines include paths, generated header dependencies, shared object lists, compiler flags, and clean/build support used by data-structure test Makefiles.

## Control Flow
Consumer Makefiles include `shared.mk`, inherit the common shim include paths and generated files, build the shared C shims, and link them with test-specific sources.

## Dependencies
Depends on the repository layout, generated headers such as bit-length/map-shift, and the shared shim source files.

## Integration Points
Connects the shared compatibility layer to VMA, maple, xarray, radix/rbtree, and interval tree test builds.

## Risks
Relative paths are layout-sensitive; generated-header ordering can break parallel builds if dependencies are incomplete.

## Test/Build Signals
`make` targets using `shared.mk` should build generated headers and shared objects before linking tests.
