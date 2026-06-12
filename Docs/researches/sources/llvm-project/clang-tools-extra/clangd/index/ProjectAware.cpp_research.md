# Research: sources/llvm-project/clang-tools-extra/clangd/index/ProjectAware.cpp

## Purpose
Implements a project-aware external index wrapper. It picks or creates an index based on the current clangd configuration and delegates queries to the matching external index.

## Important APIs/data structures
Internal `ProjectAwareIndex` implements `SymbolIndex`. It stores an `IndexFactory`, an optional `AsyncTaskRunner`, and a mutex-protected `DenseMap<Config::ExternalIndexSpec, std::unique_ptr<SymbolIndex>>`.

## Control flow
Each query calls `getIndex()`, which reads `Config::current().Index.External`. If no external index is configured, queries return no results. Otherwise the map is locked, an index is lazily created through `Gen(External, Tasks.get())`, and the query delegates to it. `estimateMemoryUsage()` sums all cached external indexes.

## Dependencies
Depends on `Config`, index types, threading, tracing, and LLVM dense maps.

## Integration points
`createProjectAwareIndex()` injects the factory because this layer cannot depend directly on a remote-index client. It lets clangd route index queries according to per-file/project configuration.

## Risks
The map lock is held while `Gen` is called, so factory latency or reentrancy can affect contention. Despite comments mentioning broader query prioritization, the implementation delegates only to the associated index. If no config is active, all queries are empty.

## Test/build signals
Tests should cover lazy factory invocation, config-specific caching, sync versus async task-runner ownership, no-index behavior, and memory accounting over multiple specs.
