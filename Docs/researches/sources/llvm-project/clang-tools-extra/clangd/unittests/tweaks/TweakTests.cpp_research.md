# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/TweakTests.cpp

## Purpose
Tests generic `Tweak::Effect::fileEdit` path behavior independent of any specific tweak.

## Important APIs/data structures
Uses an in-memory VFS, `FileManager`, `SourceManager`, `tooling::Replacements`, `Tweak::Effect::fileEdit`, and clangd test path helpers.

## Control flow
The single test creates relative files in an in-memory filesystem, creates `FileID`s for each, asks `fileEdit` to produce an edit target, and verifies the returned path is absolute under the test root.

## Dependencies
Depends on `TestFS.h`, `refactor/Tweak.h`, clang basic source/file infrastructure, LLVM VFS, LLVM expected matchers, and gtest/gmock.

## Integration points
Validates the file-edit normalization contract consumed by tweak implementations and the test harness when applying edits across files.

## Risks
Path handling is platform-sensitive. Changes to VFS current directory, test root computation, or `fileEdit` path normalization can break this test.

## Test/build signals
Passing `FileEdits.AbsolutePath` confirms clangd tweak effects report absolute paths for relative source files.
