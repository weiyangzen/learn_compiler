# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ProjectAwareIndexTests.cpp

## Purpose
This file tests `createProjectAwareIndex()`, which lazily creates and uses an external index based on the active clangd config. It verifies no index is used without config and that index construction is cached once a valid external index spec is present.

## Important APIs/Data Structures
- `IndexFactory` creates a `SymbolIndex` from `Config::ExternalIndexSpec` and an `AsyncTaskRunner`.
- `createProjectAwareIndex()` wraps the factory in a config-aware index.
- `createIndex()` builds a simple `MemIndex` containing one symbol named `"1"`.
- `FuzzyFindRequest` and `match()` query the index in tests.
- `Config::Index.External` and `WithContextValue(Config::Key, ...)` provide the active configuration.

## Control Flow
`ProjectAware.Test` creates a project-aware index, queries without config and expects no results, then installs an external file-index config and expects symbol `"1"`. `CreatedOnce` counts factory invocations, confirms no eager construction or construction without config, and verifies repeated configured queries reuse the same created index.

## Dependencies
The test depends on clangd config, test index helpers, `index/Index.h`, `index/MemIndex.h`, `index/ProjectAware.h`, ref/relation slabs, context/threading helpers, LLVM strings, and gtest/gmock.

## Integration Points
Project-aware indexes let clangd select external indexes per project/config. These tests protect lazy initialization and config gating, which are important for avoiding unnecessary index startup and cross-project leakage.

## Risks
- The fake index contains only one symbol and exercises fuzzy-find only, not refs/relations.
- Async behavior is not deeply exercised despite the factory receiving an `AsyncTaskRunner *`.
- Config equality/cache key behavior is only tested for repeated identical context.

## Test/Build Signals
Passing tests signal that project-aware indexing remains disabled without explicit external-index config and that configured indexes are created once and reused.
