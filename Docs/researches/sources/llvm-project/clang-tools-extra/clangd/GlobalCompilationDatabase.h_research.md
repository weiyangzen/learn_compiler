# Research: sources/llvm-project/clang-tools-extra/clangd/GlobalCompilationDatabase.h

## Purpose
This header defines clangd's abstract compilation database interface and its main concrete wrappers. It is the contract by which parsing, indexing, and project features obtain compile commands, fallback commands, project roots, modules, and change notifications.

## Important APIs/data structures
- `ProjectInfo` currently carries the discovered `SourceRoot`.
- `GlobalCompilationDatabase` declares `getCompileCommand()`, `getProjectInfo()`, `getProjectModules()`, `getFallbackCommand()`, `blockUntilIdle()`, and `watch()`.
- `DelegatingCDB` wraps either a borrowed or owned base database and forwards calls/events.
- `DirectoryBasedGlobalCompilationDatabase::Options` holds filesystem, revalidation intervals, config context provider, fixed compile commands directory, and fallback working directory.
- `DirectoryBasedGlobalCompilationDatabase` owns directory caches and a broadcast thread.
- `SystemIncludeExtractorFn` models compile-command mutation for query-driver system include extraction.
- `OverlayCDB` adds in-memory per-file command overrides, fallback flags, and a `CommandMangler`.

## Control flow
Consumers call `getCompileCommand()` first and fall back to `getFallbackCommand()` if no reliable command exists. Directory-based databases perform filesystem/config-backed discovery, while overlays first consult in-memory state before delegating. Change notification flows through `CommandChanged` subscriptions and can be blocked in tests with `blockUntilIdle()`.

## Dependencies
The header depends on clang tooling compile command/database types, clangd project modules, path/threading/filesystem support, LLVM function and string containers, mutexes, and optional/vector utilities.

## Integration points
This header is included by clangd server, parsing, background index, module, and configuration code. `OverlayCDB` is the integration point for LSP `DidChangeConfiguration` or per-file command overrides. `DirectoryBasedGlobalCompilationDatabase` is the normal production source of compile commands from `compile_commands.json` and `compile_flags.txt`.

## Risks
The abstraction distinguishes reliable compile commands from fallback commands, and callers must preserve that distinction. `Options::ContextProvider` affects CDB search behavior per file, so context lifetime and correctness matter. Event subscriptions can rebroadcast large file sets, and implementers must keep `blockUntilIdle()` meaningful for tests. Overlay state is mutable and synchronized; misuse of command manglers can affect all downstream compile actions.

## Test/build signals
Interface tests should use mock databases to validate delegation, watch propagation, fallback working directory handling, and overlay behavior. Build failures are likely when clang tooling compile command types, project module interfaces, or threading support APIs change.
