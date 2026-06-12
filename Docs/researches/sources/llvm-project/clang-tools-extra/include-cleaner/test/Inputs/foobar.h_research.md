# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/Inputs/foobar.h

## Purpose
Provides a transitive fixture header that includes both `bar.h` and `foo.h`.

## Important APIs/data structures
Uses `#pragma once` and two includes.

## Control flow
No runtime control flow; inclusion makes declarations from both underlying headers visible.

## Dependencies
Depends on sibling fixture headers `bar.h` and `foo.h`.

## Integration points
Used by `tool.cpp` to test replacing a broad/transitive include with a direct include of `foo.h`.

## Risks
If include order or contents change, expected removal/insertion suggestions may change.

## Test/build signals
`tool.cpp` FileCheck expectations validate that `foobar.h` is removable when only `foo()` is used.
