# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/GlobalCompilationDatabaseTests.cpp

## Purpose

This file tests clangd's global compilation database behavior: fallback command construction, overlay command overrides, watch notifications, response-file expansion, directory-based discovery of `compile_commands.json` and `compile_flags.txt`, config-controlled CDB search, project information, non-canonical paths, command inference, and CDB cache invalidation.

## Important APIs/data structures

- `DirectoryBasedGlobalCompilationDatabase` is exercised through both direct construction and `Options`, including fallback working directory, fixed compile commands directory, and `ContextProvider`.
- `OverlayCDB` is tested as a mutable overlay over an optional base `GlobalCompilationDatabase`, with fallback flags and command-adjustment callbacks.
- `cmd()` builds compact `tooling::CompileCommand` objects for overlay tests.
- `OverlayCDBTest::BaseCDB` is a minimal fake global CDB returning one real command, one fallback command, and project info rooted at `testRoot()`.
- `hasArg` and `hasFlag` are custom gmock matchers for checking command-line flags in optional commands or cached CDBs.
- `DirectoryBasedGlobalCompilationDatabaseCacheTest` is a friend-style fixture that directly calls internal `lookupCDB()` with controlled freshness timestamps.

## Control flow

Initial tests validate fallback commands for source and header-like files and the fallback working directory option. `OverlayCDBTest` then checks base lookup, overlay override insertion/removal semantics, fallback flag appending, no-base behavior, propagation of watch notifications through nested overlays, command adjustment callbacks, response-file expansion, and project info forwarding.

Directory discovery tests populate `MockFS` with nested `compile_commands.json` and `compile_flags.txt` files. They query commands to trigger discovery, call `blockUntilIdle(timeoutSeconds(10))`, and assert which files are broadcast through watchers. Separate cases cover `build/` subdirectory conventions, `compile_flags.txt` working directory selection, config policies (`NoCDBSearch`, `FixedDir`, default ancestor search), and path normalization for non-canonical filenames.

The response-file inference test uses a real temporary response file so expanded flags can be observed both for the file explicitly in the CDB and for an inferred header command. The cache fixture then manipulates mock file contents, sizes, and timestamps to assert when cached CDB objects are reused or reloaded, including precedence of `compile_commands.json` over `compile_flags.txt`.

## Dependencies

The file includes `GlobalCompilationDatabase.h`, `CompileCommands.h`, `Config.h`, `TestFS.h`, clangd path/threadsafe-FS support, Clang tooling compilation database APIs, LLVM containers/string/path/format utilities, gtest/gmock, `<chrono>`, `<fstream>`, `<optional>`, and `<string>`. It relies on both `MockFS` and temporary real files for response-file expansion.

## Integration points

The tested components provide compile commands to all clangd parsing, indexing, diagnostics, and completion work. `OverlayCDB` is the bridge for per-file editor commands and fallback flags, while `DirectoryBasedGlobalCompilationDatabase` discovers project build metadata from the filesystem. Watch notifications integrate with background rebuild/update logic by broadcasting discovered or changed files.

## Risks

Discovery is asynchronous enough to require `blockUntilIdle()`, so failures may indicate scheduling, watcher, or cache invalidation regressions. Path normalization is platform-sensitive, especially with `..` components and case/path separators. Cache tests reveal deliberate blind spots: unchanged size plus unchanged mtime can hide content changes. Response-file behavior touches real temporary files, which adds filesystem assumptions outside `MockFS`.

## Test/build signals

Passing signals include exact fallback command line and working directory contents, correct overlay override return values, expected watcher change lists, successful response-file expansion, correct config-policy behavior, correct CDB precedence and cache reuse/reload decisions, and no timeout from `blockUntilIdle(timeoutSeconds(10))`.
