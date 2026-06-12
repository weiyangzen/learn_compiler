# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/SymbolIndexManager.h

## Purpose
Declares a manager that owns multiple lazily/asynchronously-created symbol indexes and exposes a single include-fixer search API.

## Important APIs/Data Structures
`addSymbolIndex` accepts a factory returning `std::unique_ptr<SymbolIndex>` and stores it as `std::shared_future`. `search` takes an identifier, nested-search flag, and current filename.

## Control Flow
Factories are launched asynchronously when threads are enabled, or deferred otherwise. Later searches wait on each future and query all indexes.

## Dependencies
Depends on `SymbolIndex.h`, find-all-symbols data types, LLVM `StringRef`, and `<future>`. It includes MSVC warning suppression around `<future>`.

## Integration Points
Include-fixer tools add YAML/in-memory/fuzzy indexes here. `IncludeFixerSemaSource` calls `search` to get ranked header candidates.

## Risks
Index construction exceptions or null returns would surface at search time. Futures keep the indexes alive, but there is no API to remove or refresh an index. Thread behavior varies with `LLVM_ENABLE_THREADS`.

## Test/Build Signals
Tests should verify async and deferred paths, multiple index aggregation, and search behavior when factories create empty indexes. Build signal includes standard library future support.
