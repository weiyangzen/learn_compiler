# Research: sources/llvm-project/clang-tools-extra/clangd/GlobalCompilationDatabase.cpp

## Purpose
This file implements clangd's global compilation database plumbing: fallback compile commands, directory-based CDB discovery and hot reload, asynchronous broadcasting of changed compile commands, overlay commands from clients, and delegation wrappers.

## Important APIs/data structures
- `GlobalCompilationDatabase::getFallbackCommand()` synthesizes a basic clang command, using Objective-C++ header mode for `.h` or extensionless files.
- `DirectoryBasedGlobalCompilationDatabase::DirectoryCache` caches one directory's CDB and tracks `compile_commands.json`, `build/compile_commands.json`, and `compile_flags.txt` using metadata and content hashes.
- `DirectoryBasedGlobalCompilationDatabase::lookupCDB()` applies config-driven CDB search policy and returns a `CDBLookupResult` with `ProjectInfo`.
- `BroadcastThread` queues discovered CDBs and broadcasts governed files through `OnCommandChanged` without blocking foreground parsing.
- `OverlayCDB` stores per-file compile command overrides, appends fallback flags, expands response files for LSP-provided commands, and applies a command mangler.
- `DelegatingCDB` forwards API calls and rebroadcasts base change events.

## Control flow
Directory-based lookup builds candidate directories from either a fixed compile commands directory, config fixed directory, or ancestors of a dot-normalized file path. It obtains stable `DirectoryCache` objects under a map lock, then probes caches without holding the map lock. Cache loading first checks known CDB files with fast stat/hash paths, parses JSON/fixed databases when contents change, and falls back to generic compilation database plugins once. Newly discovered databases may be marked for broadcast; broadcasts are enqueued on a background thread, filtered so only files governed by that CDB are announced, and exposed through the watch event.

Overlay lookup first checks an in-memory canonicalized command map, expands response files if the command came from the overlay, falls back to the delegated database, then runs the optional mangler. Setting an overlay command canonicalizes the file path, updates the map under a mutex, and broadcasts the changed file if the command actually changed.

## Dependencies
The implementation depends on clang tooling CDB classes (`CompilationDatabase`, `JSONCompilationDatabase`, fixed databases, plugin registry), clangd config/context, filesystem abstractions (`ThreadsafeFS`, VFS), path utilities, project modules, logging/tracing, LLVM ADTs, threading, atomics, and condition variables.

## Integration points
This is central to clangd parsing, diagnostics, background indexing, and modules support. `watch()` consumers receive command-change notifications. `getProjectInfo()` and `getProjectModules()` connect CDB discovery to project-root and module logic. `OverlayCDB` integrates LSP-supplied compile commands and user/system command mangling, including system include extraction configured elsewhere.

## Risks
Thread safety is subtle: directory caches, the cache map, and broadcaster queue each have separate synchronization. Generic CDB plugins cannot be efficiently revalidated and are only tried once per directory. Response-file expansion comments note thread-safety concerns in LLVM tooling, mitigated by using the real filesystem. Broadcast filtering may be expensive because it can evaluate config and probe caches for many files. `OverlayCDB::getProjectModules()` captures the mangler by reference; correctness depends on the owning `OverlayCDB` outliving the returned project modules use.

## Test/build signals
Tests should exercise CDB discovery order, cache invalidation on size/mtime/hash changes, missing-CDB revalidation timing, fixed-dir and no-search policies, broadcasts and `blockUntilIdle()`, overlay set/clear semantics, response-file expansion, and fallback command generation. Build signals include clang tooling API changes, diagnostic/logging utilities, and threading support.
