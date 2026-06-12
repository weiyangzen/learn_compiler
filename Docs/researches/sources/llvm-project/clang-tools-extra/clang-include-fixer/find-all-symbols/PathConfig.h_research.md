# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/PathConfig.h

## Purpose
`PathConfig.h` declares the path-resolution API used by find-all-symbols to decide which header path should be associated with a symbol.

## Important APIs and Data Structures
The central API is `std::string getIncludePath(const SourceManager &, SourceLocation, const HeaderMapCollector * = nullptr)`. It forward-integrates Clang `SourceManager`/`SourceLocation` with the local `HeaderMapCollector`.

## Control Flow
The header documents the expected behavior: reject invalid or main-file locations, walk from `.inc` files back to their includer, optionally apply a collected mapping, and return an includable file path.

## Dependencies
It includes `HeaderMapCollector.h`, `clang/Basic/SourceManager.h`, and `<string>`. Names live under `clang::find_all_symbols`.

## Integration Points
Callers in symbol collection use this function when producing `SymbolInfo::FilePath`. `PragmaCommentHandler` and `STLPostfixHeaderMap` influence the collector mappings that this API may apply.

## Risks
The contract encodes a policy decision that symbols from main files produce no include path. Consumers must treat an empty result as non-indexable or unresolved.

## Test/Build Signals
Compile signal is the find-all-symbols library. Tests should check the documented contract rather than just implementation details, especially default-null collector behavior and `.inc` stack handling.
