# Research: sources/llvm-project/clang-tools-extra/clangd/support/Path.h

## Purpose

Declares clangd path aliases and helper functions for path normalization/comparison.

## Important APIs and Data Structures

Exports `Path`, `PathRef`, `maybeCaseFoldPath()`, `pathEqual()`, and `pathStartsWith()`.

## Control Flow

Callers pass path strings through these helpers instead of open-coding platform-sensitive comparisons.

## Dependencies

Depends on LLVM `StringRef` and `sys::path`.

## Integration Points

Integrated across filesystem, index, config, and remapping code that needs stable path behavior.

## Risks

The helpers do not canonicalize symlinks or normalize all lexical forms; callers must decide when stronger normalization is required.

## Test and Build Signals

Signals are compile coverage and path behavior tests on multiple host platforms.
