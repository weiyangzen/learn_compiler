# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/PathTests.cpp

## Purpose
This file tests clangd path-prefix logic, specifically whether one path is considered an ancestor or equal prefix of another.

## Important APIs/data structures
The core API is `pathStartsWith` from `support/Path.h`. `testPath` supplies normalized test-root paths.

## Control flow
The test checks equality, trailing slash handling, false positives on similar prefixes like `foo` vs `fooz`, descendant paths, and platform-specific case sensitivity guarded by `CLANGD_PATH_CASE_INSENSITIVE`.

## Dependencies
It depends on `support/Path.h`, `TestFS.h`, gtest, and gmock. Compile-time platform configuration controls case-sensitivity expectations.

## Integration points
Path-prefix checks are used in clangd filesystem, project-root, and URI logic. Correct component-aware matching prevents treating sibling paths as descendants.

## Risks
Naive string prefix matching can accept `fooz` as inside `foo`. Incorrect case handling can break Windows/macOS builds or case-sensitive POSIX behavior.

## Test/build signals
Passing indicates `pathStartsWith` handles equal paths, descendants, separators, and platform case rules correctly.
