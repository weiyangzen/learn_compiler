# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/Rename.h

## Purpose
Defines clangd's public rename API and supporting data models for inputs, results, multi-piece symbol names, and occurrence ranges.

## Important APIs/data structures
- `RenameOptions` controls affected-file limits, formatting intent, and virtual-method rename support.
- `RenameSymbolName` stores one or more name pieces, especially Objective-C selector fragments.
- `RenameInputs` packages position, new name, AST, main file path, optional FS/index, and options.
- `RenameResult` exposes target range, placeholder, local changed ranges, and complete global edits when known.
- `SymbolRange` represents possibly split occurrence ranges.
- Public functions: `rename`, `buildRenameEdit`, `adjustRenameRanges`, `getMappedRanges`, and `renameRangeAdjustmentCost`.

## Control flow
Clients construct `RenameInputs` and call `rename`. Helper APIs are used by implementation and tests to build edits from known ranges or validate stale-index adjustment behavior. The header establishes that cross-file rename requires both `FS` and `Index`, and that global changes may be empty when completeness is unknown.

## Dependencies
Depends on clangd `Protocol`, `SourceCode`, `ParsedAST`, `SymbolIndex`, Clang `IdentifierTable`/`LangOptions`, LLVM `Expected`, `SmallVector`, and standard optional/string storage.

## Integration points
This header is the contract consumed by clangd server layers and tests. `RenameOptions::WantFormat` is explicitly meaningful at the server layer rather than in the core rename engine.

## Risks
The API relies on sorted, duplicate-free occurrence vectors for helper functions. Objective-C selectors require callers to handle multi-piece names correctly. Consumers must interpret empty `GlobalChanges` as unknown completeness, not necessarily no edits.

## Test/build signals
Compile-time signal is consistency with `Rename.cpp` definitions. Unit tests should cover all helper preconditions and result semantics, especially incomplete global rename and Objective-C multi-range occurrences.
