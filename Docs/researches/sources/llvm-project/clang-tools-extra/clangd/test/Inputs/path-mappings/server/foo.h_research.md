# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/path-mappings/server/foo.h

## Purpose

Provides a server-side path-mapping fixture header.

## Important APIs and Data Structures

Defines `int foo() { return 42; }` so mapped paths have a concrete symbol to parse/index.

## Control Flow

Path-mapping tests resolve client/server file names to this header and verify contents are accessible after mapping.

## Dependencies

Depends on clangd path mapping and test VFS/file layout.

## Integration Points

Integrated with path mapping tests that compare client and server roots.

## Risks

Moving or renaming the file invalidates hard-coded mapping expectations.

## Test and Build Signals

Signals are tests that open, parse, or index `foo.h` through a mapped server path.
