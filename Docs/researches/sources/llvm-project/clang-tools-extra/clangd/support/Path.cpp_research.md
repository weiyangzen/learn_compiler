# Research: sources/llvm-project/clang-tools-extra/clangd/support/Path.cpp

## Purpose

Implements portable path comparison and ancestor checks for clangd.

## Important APIs and Data Structures

`maybeCaseFoldPath()`, `pathEqual()`, and `pathStartsWith()` are the exported functions.

## Control Flow

Case folding and equality are platform-conditioned: Windows-style builds compare case-insensitively, while other builds preserve case. `pathStartsWith()` checks absolute paths component-wise under a chosen path style.

## Dependencies

Depends on `Path.h` and LLVM path utilities.

## Integration Points

Used wherever clangd compares file identities, path prefixes, workspace roots, or configuration paths.

## Risks

Path semantics vary across filesystems; case-insensitive comparison is compile-time/platform based and may not match every mounted filesystem.

## Test and Build Signals

Signals are path unit tests for case sensitivity, component boundaries, absolute path assertions, and native/posix/windows styles.
