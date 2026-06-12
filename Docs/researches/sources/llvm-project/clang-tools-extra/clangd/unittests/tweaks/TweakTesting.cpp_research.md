# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/TweakTesting.cpp

## Purpose
Implements reusable test helpers for clangd tweak unit tests, including snippet wrapping, tweak preparation/application, availability checks, and workspace-based multi-file application.

## Important APIs/data structures
Defines `wrapping`, `wrap`, `unwrap`, `rangeOrPoint`, internal `applyTweak`, `TweakTest::apply`, `TweakTest::build`, `TweakTest::isAvailable`, `decorate`, and `TweakWorkspaceTest::apply`.

## Control flow
Annotated code is wrapped according to `CodeContext`, parsed into `TestTU` or `TestWorkspace`, converted to a `SelectionTree`, passed to `prepareTweak`, then either reports unavailable, error/message, or applies edits and unwraps the main file.

## Dependencies
Depends on `TweakTesting.h`, `SourceCode.h`, `TestTU.h`, `refactor/Tweak.h`, LLVM errors, gtest/gmock, and clangd `ParsedAST`.

## Integration points
This is the central bridge between gtests and production tweak registration/application. It also supports extra files, virtual filesystem access, indices, and multi-file edit assertions.

## Risks
Shared harness behavior affects many tweak suites. Selection offset adjustment, wrapper unwrapping, edit-map handling, and swallowed prepare errors are high-impact areas.

## Test/build signals
Covered indirectly by all tweak unit tests. Failures here often appear as widespread `"unavailable"`, `"bad edits"`, or mismatched output.
