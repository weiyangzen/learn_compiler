# Research: sources/llvm-project/clang-tools-extra/clangd/index/ProjectAware.h

## Purpose
Declares the factory interface for project-aware external indexes. It abstracts creation of concrete external/remote indexes away from config-sensitive routing code.

## Important APIs/data structures
`IndexFactory` is a `std::function` taking a non-None `Config::ExternalIndexSpec` and optional `AsyncTaskRunner*`, returning a `std::unique_ptr<SymbolIndex>`. `createProjectAwareIndex(IndexFactory, bool Sync)` creates the routing index.

## Control flow
Callers provide a factory and sync flag. The implementation uses the factory lazily when a configuration requires an external index. If `Sync` is false, an async task runner is owned by the wrapper.

## Dependencies
Depends on `Config.h`, `Index.h`, and threading support.

## Integration points
Used by clangd features that need a symbol index but want index selection to follow the current project configuration.

## Risks
The factory must handle high-latency work through `AsyncTaskRunner` when provided. The header states specs are never `None`; factory implementations can rely on this but should still be robust.

## Test/build signals
Tests should validate factory type compatibility, sync flag behavior through implementation, and integration with fake `Config::ExternalIndexSpec` values.
