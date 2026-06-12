# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TestFS.cpp

## Purpose
This file implements clangd unit-test filesystem helpers. It provides a fake compilation database, deterministic test-root path helpers, and a custom `test:` URI scheme backed by the same test path model.

## Important APIs/Data Structures
Implemented APIs include `MockCompilationDatabase::getProjectInfo`, `MockCompilationDatabase::getCompileCommand`, `testRoot`, `testPath`, and the local `TestScheme` subclass of `URIScheme`. The helper `pathConsumeFront` supports URI path parsing. The implementation uses `tooling::CompileCommand`, `ProjectInfo`, `PathRef`, and URI scheme registration.

## Control Flow
Compile-command lookup starts from a configured command or a default command, remaps bare filenames into the test directory, appends extra flags, and returns the command for a requested file. `testPath` joins input paths under the canonical test root. `TestScheme` translates between filesystem paths and compact `test:` URIs and registers itself statically.

## Dependencies
It depends on `TestFS.h`, `GlobalCompilationDatabase.h`, `URI.h`, clangd logging/path support, LLVM path utilities, and optional values. It uses clang tooling's compile-command type for the mock database.

## Integration Points
These helpers are used by many clangd tests to make paths, compile commands, and file URIs deterministic across platforms. The registered `test:` URI scheme is also consumed by symbol/index tests that assert exact URI strings.

## Risks
Path normalization and platform-specific separators are the main risks. The static URI scheme registration can affect tests globally, and compile-command defaults must stay compatible with parser/test harness expectations.

## Test/Build Signals
Build signals are successful linkage of the shared clangd unittest support library. Runtime signals are indirect: tests using `testPath`, `MockCompilationDatabase`, or `test:` URIs should produce stable paths and compile commands on Unix and Windows path styles.
